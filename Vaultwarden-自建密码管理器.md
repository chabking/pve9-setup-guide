# Vaultwarden 自建密码管理器：轻量部署 + Nginx 反代 + SSL 完整记录

> 用 Docker 跑了一个 Vaultwarden 实例，配合 Nginx 反代和自签名证书，内网自用密码管理器。记录一下配置过程，方便以后参考。

---

## 一、Docker Compose 部署

Vaultwarden 是 Bitwarden 的 Rust 重写实现，资源占用远低于官方版，适合跑在小机器上。

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:1.36.0
    container_name: vaultwarden
    restart: unless-stopped
    environment:
      - SIGNUPS_ALLOWED=true      # 第一次运行时设为 true，注册后改为 false
      - SHOW_PASSWORD_HINTS=false  # 禁用密码提示，减少逻辑处理
      - INVITATIONS_ALLOWED=false  # 禁用邀请
      - ROCKET_WORKERS=10          # 默认通常较多，小板子可以设为 10 左右
      - I_REALLY_WANT_VOLATILE_STORAGE=false
      - LOG_LEVEL=warn
      - EXTENDED_LOGGING=false
      - ADMIN_TOKEN='$argon2id$v=19$m=65540,t=3,p=4.....'
      - TZ=Asia/Shanghai
    volumes:
      - ./vw-data:/data
    ports:
      - 18080:80
    deploy:
      resources:
        limits:
          memory: 256M
```

关键参数说明：

| 参数 | 说明 |
|------|------|
| `SIGNUPS_ALLOWED` | 先开着注册管理员账号，注册完改为 `false` |
| `SHOW_PASSWORD_HINTS` | 关闭密码提示，减少安全风险 |
| `INVITATIONS_ALLOWED` | 自用不需要邀请功能 |
| `ADMIN_TOKEN` | 管理员面板密码，用下方命令生成 Argon2id hash |

### 生成 Admin Token

先通过容器内的工具生成一个加密的管理员密码：

```bash
docker run --rm -it vaultwarden/server:1.36.0 /vaultwarden hash
```

按提示输入密码，会输出类似 `$argon2id$v=19$m=65540,t=3,p=4$...` 的 hash 值。**注意**：docker-compose 里 `$` 会被当成变量引用，需要把每个 `$` 写成 `$$` 来转义：

```yaml
- ADMIN_TOKEN='$$argon2id$$v=19$$m=65540,t=3,p=4$$.....'
```

> **⚠️ 踩坑提醒**：如果直接复制 hash 到 docker-compose.yml 没用 `$$`，Vaultwarden 会因读取不到正确的 `ADMIN_TOKEN` 而导致 `/admin` 页面无法访问。启动后访问 `https://your-domain/admin` 即可进入管理面板。
| `ROCKET_WORKERS=10` | 小机器够用，默认值通常偏高 |
| `memory: 256M` | 内存硬限制，Vaultwarden 本身很省 |
| `18080:80` | 映射到非特权端口，避免端口冲突 |

> **注意**：Vaultwarden 容器内只暴露 HTTP（80 端口），SSL 交给前面的 Nginx 处理。

---

## 二、Nginx 反代 + SSL

### 生成自签名证书

内网环境不需要 CA 签发的证书，自己签一个 10 年有效期的就够了：

```bash
sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/vaultwarden.key \
  -out /etc/nginx/ssl/vaultwarden.crt \
  -subj "/C=CN/ST=GD/L=SZ/O=HomeLab/CN=chabking.qzz.io"
```

### Nginx 站点配置

新建 `/etc/nginx/conf.d/vw.conf`（独立配置文件，不混在 `sites-enabled/` 里，方便管理）：

```nginx
server {
    listen 443 ssl default_server;
    server_name _;

    ssl_certificate /etc/nginx/ssl/vaultwarden.crt;
    ssl_certificate_key /etc/nginx/ssl/vaultwarden.key;

    location / {
        proxy_pass http://127.0.0.1:18080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### HTTP → HTTPS 强制跳转

编辑 `/etc/nginx/sites-enabled/default`，把 80 端口的请求全部 301 到 HTTPS：

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}
```

---

## 三、架构一览

```
用户
  │
  ▼  HTTPS (443)
Nginx (SSL 终结 + 反代)
  │
  ▼  HTTP (127.0.0.1:18080)
Vaultwarden (Docker, 256M 内存限制)
  │
  ▼
./vw-data/ (持久化数据)
```

- Nginx 在外面终结 SSL，Vaultwarden 只走内部 HTTP
- 自签名证书适用于内网场景，前面可以再接 Cloudflare Tunnel 处理公网 TLS
- 数据挂载到 `./vw-data`，方便备份

---

## 总结

- ✅ Vaultwarden 1.36.0，Docker 部署，内存限制 256M
- ✅ Admin 面板已启用，密码用 Argon2id hash 配置
- ✅ Nginx 443 反代，含必要的转发 header
- ✅ 自签名 SSL 证书，10 年有效期
- ✅ HTTP → HTTPS 强制跳转
- ✅ 配置独立、职责分离，方便维护

> 下一步可以考虑：接入 Cloudflare Tunnel 实现公网访问、配置定时备份 vw-data、注册完马上关掉 SIGNUPS_ALLOWED。