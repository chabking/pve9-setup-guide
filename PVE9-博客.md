# Proxmox VE 9 踩坑记录：从装系统到All in One 完整指南

> 最近装了一套 PVE 9 环境，记录一下从基础配置到虚拟化直通的全过程，涵盖 mDNS、Fail2ban、GPU 直通、OpenWRT 旁路由等环节，希望对同样在折腾的朋友有点帮助。

---

## 一、安装后的基础网络配置：mDNS

PVE 装好后默认主机名是 `pve`，但局域网里直接用 `pve.local` 访问需要启用 mDNS。

```bash
apt-get install avahi-daemon avahi-utils
```

安装后验证：

```bash
avahi-resolve-host-name $(hostname).local
```

如果返回了 IP 地址，说明 mDNS 解析正常，之后浏览器里直接打 `pve.local:8006` 就能进管理界面，不用记 IP 了。

---

## 二、一键优化工具：PVE Tools

网上有一份社区维护的 PVE 优化脚本，集成了换源、去订阅弹窗等常用操作：

```bash
curl -sSL -o pve-tools.sh https://ghfast.top/raw.githubusercontent.com/Mapleawaa/PVE-Tools-9/main/PVE-Tools.sh
```

下载后按提示执行即可。如果遇到 GitHub 访问慢的问题，上面的链接已经用了 ghfast 代理加速。

---

## 三、挂载数据盘

系统装好后加了一块数据盘，需要手动挂载：

```bash
echo '/dev/sda1 /data ext4 defaults 1 2' >> /etc/fstab
mount -a
```

这样重启后会自动挂载到 `/data`，后续 ISO 镜像、VM 磁盘都能往这里放，不占用系统盘空间。

---

## 四、Fail2ban 防护

PVE 暴露在公网或内网时，SSH 和 Web 管理界面（8006 端口）是攻击者的主要目标。Fail2ban 可以自动封禁暴力破解的 IP。

### 安装

```bash
apt-get install fail2ban
```

### 配置规则

`/etc/fail2ban/jail.local`：

```ini
[DEFAULT]
bantime  = 8h
findtime  = 10m
maxretry = 5

[sshd]
enabled = true
backend = systemd

[proxmox]
enabled = true
port = 8006
filter = proxmox
backend = systemd
maxretry = 3
bantime = 8h
```

PVE 的认证日志比较特殊，需要写一个自定义 filter：

`/etc/fail2ban/filter.d/proxmox.conf`：

```ini
[Definition]
failregex = authentication failure; rhost=<HOST> user=.* msg=.*
ignoreregex =
journalmatch = _SYSTEMD_UNIT=pvedaemon.service
```

这里给 Proxmox 的防护更严格一些：**3 次失败就封 8 小时**，因为 Web 界面是暴力破解的重灾区。

配置好之后：

```bash
systemctl restart fail2ban
fail2ban-client status proxmox
```

---

## 五、GPU 直通：给 Windows 11 虚拟机分配核显

这部分是整篇最折腾的一环，目标是让 PVE 上的 Windows 11 虚拟机直接使用物理机的 Intel N100 核显（Q10 架构），实现硬件加速。

### 虚拟机配置

先看最终的 VM 配置文件（`/etc/pve/qemu-server/100.conf`）：

```
agent: 1
args: -device vfio-pci,host=00:02.0,id=hostpci0,bus=pcie.0,addr=0x02.0,romfile=/usr/share/kvm/12-n100-q10.rom -set device.hostpci0.bus=pcie.0 -set device.hostpci0.addr=0x02.0 -set device.hostpci0.x-igd-gms=0x2 -set device.hostpci0.x-igd-opregion=on
bios: ovmf
boot: order=scsi0;ide2;ide0;net0
cores: 4
cpu: host,hidden=1
efidisk0: data:100/vm-100-disk-0.qcow2,efitype=4m,ms-cert=2023,pre-enrolled-keys=1,size=528K
ide0: data:iso/virtio-win-0.1.285.iso,media=cdrom,size=771138K
ide2: none,media=cdrom
machine: pc-q35-10.1
memory: 8192
meta: creation-qemu=10.1.2,ctime=1777202314
net0: virtio=BC:24:11:BD:5D:20,bridge=vmbr0
numa: 0
ostype: win11
scsi0: data:100/vm-100-disk-1.qcow2,iothread=1,size=50G
scsihw: virtio-scsi-single
smbios1: uuid=b684fee5-c6b1-446d-8610-5312724fca74
sockets: 1
tpmstate0: data:100/vm-100-disk-2.qcow2,size=4M,version=v2.0
usb0: host=3-4
vga: none
vmgenid: 06be4d14-c467-4945-a159-649b26494337
```

### 关键要点

| 配置项 | 作用 |
|--------|------|
| `bios: ovmf` | 必须使用 UEFI 启动，传统 BIOS 不支持 GPU 直通 |
| `machine: pc-q35-10.1` | Q35 芯片组，PCIe 直通必需 |
| `cpu: host,hidden=1` | 暴露宿主机 CPU 特性 + 隐藏 KVM 虚拟化标记（部分驱动需要） |
| `vga: none` | 虚拟显卡关闭，完全由直通的物理 GPU 输出 |
| `args: -device vfio-pci,...` | 直通 Intel 核显，附带 GVT-g 和 OpRegion 参数 |
| `romfile=.../12-n100-q10.rom` | N100 的核显 GOP ROM，解决引导黑屏问题 |

**特别提醒**：`romfile` 这个参数很关键。N100 的 Q10 核显如果没有正确加载 GOP ROM，Windows 启动后可能黑屏或只有基本显示驱动。ROM 文件需要从主板 BIOS 提取或从社区下载。

USB 直通用 `usb0: host=3-4` 直接把物理 USB 设备透传给虚拟机，Windows 里即插即用。

---

## 六、OpenWRT 旁路由

最后在 PVE 里跑了一个 OpenWRT 虚拟机作为旁路由，实现科学上网和广告过滤。

### 编译固件

使用 ImmortalWRT 的在线固件定制器：

> [https://firmware-selector.immortalwrt.org/](https://firmware-selector.immortalwrt.org/)

选好架构和需要的包：

```
luci-i18n-firewall-zh-cn \
luci-i18n-filebrowser-zh-cn \
luci-app-argon-config \
luci-i18n-argon-config-zh-cn \
luci-i18n-package-manager-zh-cn \
luci-i18n-ttyd-zh-cn \
luci-i18n-passwall-zh-cn \
luci-app-openclash \
luci-i18n-homeproxy-zh-cn \
openssh-sftp-server
```

### 首次启动脚本

编译完成后，在固件首次启动时跑一个初始化脚本，自动适配网络环境：

```bash
# 设置默认 WAN 防火墙为 ACCEPT，方便首次通过 WebUI 访问
uci set firewall.@zone[1].input='ACCEPT'
uci commit firewall

# 设置主机名映射，解决安卓原生 TV 首次连不上网的问题
uci add dhcp domain
uci set "dhcp.@domain[-1].name=time.android.com"
uci set "dhcp.@domain[-1].ip=203.107.6.88"
uci commit dhcp

# 根据网卡数量自动配置网络
count=0
for iface in $(ls /sys/class/net | grep -v lo); do
  if [ -e /sys/class/net/$iface/device ] && [[ $iface == eth* || $iface == en* ]]; then
    count=$((count + 1))
  fi
done
if [ "$count" -eq 1 ]; then
    # 单网卡：设为 DHCP 模式，方便直连光猫/上级路由
    uci set network.lan.proto='dhcp'
    uci commit network
elif [ "$count" -gt 1 ]; then
    # 多网卡：设为静态 IP，作为旁路由
    uci set network.lan.ipaddr='192.168.100.1'
    uci commit network
fi
```

这个脚本会自动判断是单网卡（接上级路由/DHCP）还是多网卡（旁路由静态 IP），省去手动配置的麻烦。

### 旁路由设置

进后台后手动配置网络：

```
vi /etc/config/network
```

- LAN 口设为 **静态 IP**：`192.168.100.4`
- 设置 DNS
- **关闭防火墙**
- **关闭 DHCP**（由主路由分配 IP）
- 开启 **IP 动态伪装**（MASQUERADE）

然后安装代理插件：

- **HomeProxy** → 开启代理
- **PassWall** → 测速选节点
- **OpenClash** → 安装内核后启用

几个插件可以配合使用，PassWall 测速选最快的节点，HomeProxy 或 OpenClash 接管流量。

---

## 总结

目前这套 PVE 9 环境运行了：

- ✅ **Windows 11** 直通 N100 核显，日常轻度办公 + 影音
- ✅ **OpenWRT** 旁路由，全家科学上网
- ✅ **Fail2ban** 双保险，SSH + Web 界面防爆破
- ✅ **mDNS** 局域网内域名访问

整体功耗不高，N100 的能效比确实很适合做 All in One 宿主机。后续计划再加一个 NAS 虚拟机（TrueNAS 或 OMV）挂载数据盘，把存储也统一管理起来。

如果你也是 PVE 9 + N100 的配置，希望这篇记录能帮你少踩几个坑 🚀