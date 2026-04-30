
1.mDns
apt-get install avahi-daemon avahi-utils
avahi-resolve-host-name $(hostname).local
2.pve-tool
curl -sSL -o pve-tools.sh https://ghfast.top/raw.githubusercontent.com/Mapleawaa/PVE-Tools-9/main/PVE-Tools.sh
3.disk
echo /dev/sda1 /data ext4 defaults 1 2 >> /etc/fstab
4.fail2ban

```shell
cat /etc/fail2ban/jail.local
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


cat /etc/fail2ban/filter.d/proxmox.conf
[Definition]
failregex = authentication failure; rhost=<HOST> user=.* msg=.*
ignoreregex =
journalmatch = _SYSTEMD_UNIT=pvedaemon.service
```
5.直通
```shell
root@pve:~# cat /etc/pve/qemu-server/100.conf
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


6.openwrt
编译：
https://firmware-selector.immortalwrt.org/
luci-i18n-firewall-zh-cn luci-i18n-filebrowser-zh-cn luci-app-argon-config luci-i18n-argon-config-zh-cn luci-i18n-package-manager-zh-cn luci-i18n-ttyd-zh-cn luci-i18n-passwall-zh-cn luci-app-openclash luci-i18n-homeproxy-zh-cn openssh-sftp-server
# 设置默认wan口防火墙打开 方便虚拟机用户首次访问webui
uci set firewall.@zone[1].input='ACCEPT'
uci commit firewall
# 设置主机名映射 解决安卓原生TV首次连不上网的问题
uci add dhcp domain
uci set "dhcp.@domain[-1].name=time.android.com"
uci set "dhcp.@domain[-1].ip=203.107.6.88"
uci commit dhcp
# 根据网卡数量配置网络
count=0
for iface in $(ls /sys/class/net | grep -v lo); do
  # 检查是否有对应的设备，并且排除无线网卡
  if [ -e /sys/class/net/$iface/device ] && [[ $iface == eth* || $iface == en* ]]; then
    count=$((count + 1))
  fi
done
if [ "$count" -eq 1 ]; then
    # 单个网卡，设置为 DHCP 模式
    uci set network.lan.proto='dhcp'
    uci commit network
elif [ "$count" -gt 1 ]; then
    # 多个网卡，保持静态 IP
    uci set network.lan.ipaddr='192.168.100.1'
    uci commit network
fi

设置：
vi /etc/config/network -> 192.168.100.4
lan静态ip、dns、无防火墙、dhcp关闭、ip动态伪装
homeproxy开代理、passwall测速、安装openclash内核



