# RackNerd VPS：Xray + XHTTP + Caddy + 美国住宅 ip,SOCKS5 分流部署指南

> 本环境：Ubuntu 26.04
> 代理协议：VLESS + XHTTP + TLS
> Web 服务：Caddy
> 入口域名：`vps域名`
> 入口端口：`443`
> Xray 本地端口：`10000`
> 美国住宅 SOCKS5：`ip:prot`

## 一、最终部署架构

```
                    电脑 / v2rayN / clash
                          |
                          | VLESS + XHTTP + TLS
                          |
                          v
                      域名:443
                          |
                          v
                    Caddy 服务
                 TLS 证书自动申请
                 HTTPS 反向代理
                          |
                          | HTTP/2 h2c
                          |
                          v
                  Xray 127.0.0.1:10000
                          |
                          v
                      路由分流
                     /        \
                    /          \
                   v            v
          美国住宅 SOCKS5     VPS 直连
           		  ip          Freedom
                   |
                   v
             AI 网站等指定域名
```

### 1.1 各组件的作用

| 组件   | 作用                                            |
| ------ | ----------------------------------------------- |
| Xray   | 代理协议处理、用户验证、流量分流                |
| VLESS  | 客户端与服务器之间的代理协议                    |
| XHTTP  | HTTP 传输方式                                   |
| TLS    | 加密客户端与服务器之间的连接                    |
| Caddy  | 自动申请 TLS 证书、接收 HTTPS 请求并转发给 Xray |
| SOCKS5 | 美国静态住宅 IP 出口                            |

### 1.2 流量分流规则

| 流量类型          | 出口              |
| ----------------- | ----------------- |
| OpenAI、ChatGPT   | 美国住宅 SOCKS5   |
| Anthropic、Claude | 美国住宅 SOCKS5   |
| Google、Gemini    | 美国住宅 SOCKS5   |
| Perplexity        | 美国住宅 SOCKS5   |
| Grok、x.ai        | 美国住宅 SOCKS5   |
| Midjourney        | 美国住宅 SOCKS5   |
| IP 检测网站       | 美国住宅 SOCKS5   |
| 其他普通网站      | RackNerd VPS 直连 |
| 私有 IP 地址      | 阻止访问          |

**注意：** 住宅 SOCKS5 的用户名和密码需要在 Xray 配置中填写，不要公开分享配置文件。

# 二、部署前准备

## 2.1 确认 VPS 环境

SSH 登录 VPS，执行：

```
cat /etc/os-release

uname -m

curl -4 -s https://api.ipify.org
echo
```

确认：

- 系统为 Ubuntu。
- CPU 架构通常为 `x86_64`。
- 能正常获取 VPS 公网 IPv4。

如果系统不是 Ubuntu，先不要继续执行后面的 Ubuntu 命令。

## 2.2 检查域名 DNS

登录 Spaceship(本方案使用) 域名管理后台，进入 Advanced DNS。

确认有以下记录：

| 类型 | Host | Answer        |
| ---- | ---- | ------------- |
| A    | pro  | VPS 公网 IPv4 |

这里填写的是 **RackNerd VPS 的公网 IP**，不是美国住宅 SOCKS5 的 IP。

DNS 不需要填写端口。

服务器上执行：

```
getent ahostsv4 xxx.xxx.com(购买的域名)
```

返回的 IP 必须与下面命令获取的 VPS 公网 IP 一致：

```
curl -4 -s https://api.ipify.org
```

如果不一致，先修正 DNS，再继续。

如果域名存在错误的 AAAA 记录，也需要检查并修正，避免 IPv6 指向错误服务器。

# 三、系统基础配置

以下命令均在 VPS 的 root 账户下执行。

## 3.1 更新系统

```
apt update

apt upgrade -y

apt install -y curl wget unzip socat nano vim git jq
```

## 3.2 设置时区

```
timedatectl set-timezone Asia/Shanghai

timedatectl
```

## 3.3 开启 BBR

创建配置文件：

```
cat > /etc/sysctl.d/99-bbr.conf <<'EOF'
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
EOF
```

应用配置：

```
sysctl --system
```

检查：

```
sysctl net.ipv4.tcp_congestion_control

sysctl net.core.default_qdisc
```

预期结果：

```
net.ipv4.tcp_congestion_control = bbr
net.core.default_qdisc = fq
```

如果内核不支持 BBR，需要先检查内核版本，不要盲目继续。

## 3.4 配置防火墙

先放行 SSH，避免启用防火墙后无法连接服务器。

```
ufw allow OpenSSH

ufw allow 80/tcp

ufw allow 443/tcp

ufw enable
```

查看状态：

```
ufw status
```

需要开放的公网端口：

| 端口    | 用途                 |
| ------- | -------------------- |
| 22/TCP  | SSH                  |
| 80/TCP  | Caddy 申请及续期证书 |
| 443/TCP | 客户端代理入口       |

如果你的 SSH 使用非 22 端口，必须先放行实际 SSH 端口。

Xray 的 10000 端口只监听本机，不需要对公网开放。

# 四、安装 Xray

## 4.1 安装 Xray

执行官方安装脚本：

```
bash -c "$(curl -L https://github.com/XTLS/Xray-install/raw/main/install-release.sh)" @ install
```

检查版本：

```
xray version
```

查看服务：

```
systemctl status xray --no-pager
```

安装后主要文件位置：

| 文件       | 路径                               |
| ---------- | ---------------------------------- |
| Xray 程序  | `/usr/local/bin/xray`              |
| 配置目录   | `/usr/local/etc/xray/`             |
| 主配置文件 | `/usr/local/etc/xray/config.json`  |
| 服务文件   | `/etc/systemd/system/xray.service` |

## 4.2 生成 UUID

执行：

```
xray uuid
```

得到一串 UUID，例如：

```
xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

复制保存。

后续 Xray 服务端和 v2rayN(或者Clash Verge) 客户端必须使用同一个 UUID。

## 4.3 准备 XHTTP 路径

本指南使用：

```
/xhttp-7f3a9c2d/
```

客户端、Xray、Caddy 三处必须保持一致。

也可以自行生成随机路径，但修改后必须同步更新三个地方。

# 五、配置 Xray 和美国住宅 SOCKS5

## 5.1 编辑 Xray 配置

执行：

```
nano /usr/local/etc/xray/config.json
```

删除原有内容，写入以下完整配置。

**先替换六个占位内容：**

- `替换为你的UUID`
- XHTTP路径
- 填写住宅ip和port
- `填写住宅SOCKS5用户名`
- `填写住宅SOCKS5密码`

```
{
  "log": {
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "tag": "vless-xhttp-in",
      "listen": "127.0.0.1",
      "port": 10000,
      "protocol": "vless",
      "settings": {
        "clients": [
          {
            "id": "替换为你的UUID",
            "email": "vless-user"
          }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "none",
        "xhttpSettings": {
          "path": "XHTTP 路径",
          "mode": "auto"
        }
      }
    }
  ],
  "outbounds": [
    {
      "tag": "residential_socks5",
      "protocol": "socks",
      "settings": {
        "servers": [
          {
            "address": "住宅ip",
            "port": 住宅prot,
            "users": [
              {
                "user": "填写住宅SOCKS5用户名",
                "pass": "填写住宅SOCKS5密码"
              }
            ]
          }
        ]
      }
    },
    {
      "tag": "vps_direct",
      "protocol": "freedom",
      "settings": {}
    },
    {
      "tag": "block",
      "protocol": "blackhole",
      "settings": {}
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      {
        "type": "field",
        "domain": [
          "domain:openai.com",
          "domain:chatgpt.com",
          "domain:oaistatic.com",
          "domain:oaiusercontent.com",
          "domain:anthropic.com",
          "domain:claude.ai",
          "domain:google.com",
          "domain:googleapis.com",
          "domain:gstatic.com",
          "domain:gemini.google.com",
          "domain:perplexity.ai",
          "domain:x.ai",
          "domain:grok.com",
          "domain:midjourney.com",
          "domain:ipinfo.io",
          "domain:whoer.net",
          "domain:scamalytics.com"
        ],
        "outboundTag": "residential_socks5"
      },
      {
        "type": "field",
        "ip": [
          "geoip:private"
        ],
        "outboundTag": "block"
      },
      {
  		"type": "field",
  		"network": "tcp,udp",
 		"outboundTag": "vps_direct"
	  }
    ]
  }
}
```

这份配置记录的 AI 网站及 IP 检测网站分流目标。

## 5.2 保存配置

nano 操作：

```
Ctrl + O
Enter
Ctrl + X
```

设置配置文件权限：

```
chown root:xray /usr/local/etc/xray/config.json

chmod 640 /usr/local/etc/xray/config.json
```

## 5.3 检查 Xray 配置

执行：

```
xray run -test -config /usr/local/etc/xray/config.json
```

预期：

```
Configuration OK.
```

如果出现错误，不要启动服务，先修正配置。

## 5.4 启动 Xray

```
systemctl enable xray

systemctl restart xray
```

检查：

```
systemctl status xray --no-pager
```

检查本机监听端口：

```
ss -lntp | grep 10000
```

预期监听：

```
127.0.0.1:10000
```

**到这里，Xray 的代理协议、用户认证和流量分流配置已经完成。**

# 六、安装 Caddy

Caddy 负责：

1. 自动申请 HTTPS 证书。
2. 自动续期证书。
3. 监听公网 443 端口。
4. 将 XHTTP 请求转发给本机 Xray。

## 6.1 添加官方软件源

执行：

```
apt install -y debian-keyring debian-archive-keyring apt-transport-https curl gnupg
```

添加 GPG 密钥：

```
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
```

添加软件源：

```
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list
```

更新软件源：

```
apt update
```

安装：

```
apt install -y caddy
```

检查：

```
caddy version

systemctl status caddy --no-pager
```

## 6.2 创建网站目录

```
mkdir -p /var/www/html
```

创建简单的网页：

```
cat > /var/www/html/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Welcome</title>
</head>
<body>
  <h1>Welcome word</h1>
</body>
</html>
EOF
```

# 七、配置 Caddy 反向代理

## 7.1 编辑 Caddyfile

```
nano /etc/caddy/Caddyfile
```

删除原内容，写入：

```
pro.yuritcoco.xyz {

    @xhttp path /xhttp-7f3a9c2d/*

    handle @xhttp {
        reverse_proxy h2c://127.0.0.1:10000 {
            flush_interval -1
        }
    }

    handle {
        root * /var/www/html
        file_server
    }
}
```

注意：

- 域名必须是 `pro.yuritcoco.xyz`。
- 路径必须与 Xray 配置中的 `xhttpSettings.path` 一致。
- `h2c://127.0.0.1:10000` 表示 Caddy 通过明文 HTTP/2 将请求转发给本机 Xray。
- 不要把 Xray 的 10000 端口开放到公网。
- `flush_interval -1` 用于关闭反向代理响应缓冲，适合低延迟流式传输。

## 7.2 检查 Caddy 配置

```
caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

预期：

```
Valid configuration
```

如果配置验证失败，先修正，不要直接重启。

## 7.3 重载 Caddy

```
systemctl enable caddy

systemctl reload caddy
```

检查：

```
systemctl status caddy --no-pager
```

检查监听：

```
ss -lntp | grep -E ':(80|443)\b'
```

## 7.4 检查 TLS 证书申请

查看日志：

```
journalctl -u caddy -n 80 --no-pager
```

重点检查是否成功申请：

```
xxx.com(域名)
```

如果证书申请失败，重点排查：

1. DNS A 记录是否指向当前 VPS。
2. 80 和 443 端口是否开放。
3. RackNerd 是否存在额外的网络防火墙。
4. 域名是否有错误的 AAAA 记录。
5. Caddy 日志中是否存在 ACME 错误。

浏览器访问：

```
https://域名
```

正常情况下应该能够看到前面创建的 Welcome 页面。

# 八、检查服务端整体状态

执行：

```
echo "===== Xray ====="
systemctl status xray --no-pager

echo
echo "===== Caddy ====="
systemctl status caddy --no-pager

echo
echo "===== 端口 ====="
ss -lntp | grep -E ':(80|443|10000)\b'

echo
echo "===== DNS ====="
getent ahostsv4 域名

echo
echo "===== 防火墙 ====="
ufw status
```

正常情况下：

| 项目      | 预期状态         |
| --------- | ---------------- |
| Xray      | active (running) |
| Caddy     | active (running) |
| 80/TCP    | Caddy 监听       |
| 443/TCP   | Caddy 监听       |
| 10000/TCP | 仅监听 127.0.0.1 |
| DNS       | 指向 VPS 公网 IP |

# 九、v2rayN 客户端配置

打开 Windows 上的 v2rayN。

添加 VLESS 节点。

## 9.1 基本参数

| 参数     | 配置            |
| -------- | --------------- |
| 地址     | `域名`          |
| 端口     | `443`           |
| 用户 ID  | 前面生成的 UUID |
| 加密方式 | `none`          |
| 流控     | 留空            |
| 传输协议 | `xhttp`         |
| 传输安全 | `tls`           |

## 9.2 TLS 参数

| 参数           | 配置          |
| -------------- | ------------- |
| SNI            | 域名          |
| ALPN           | `h2`          |
| Allow Insecure | 关闭          |
| Fingerprint    | 可选择 chrome |

## 9.3 XHTTP 参数

| 参数 | 配置               |
| ---- | ------------------ |
| Path | `/xhttp-7f3a9c2d/` |
| Mode | `auto`             |

注意：

- 客户端 UUID 与服务端 UUID 必须一致。
- 客户端 Path 与服务端 Path 必须一致。
- 域名、SNI 保持一致。
- 不要填写美国住宅 SOCKS5 的 IP 作为服务器地址。
- 不要填写 VPS 的 10000 端口作为客户端端口。

保存节点，选择该节点连接。

# 十、Clash  Verge客户端配置(移动端Clash Meta用一套yml)

选择本地，然后把yml导入进去，移动端导入使用同一份配置即可。

![img](.\images\img.png)

```yml

mixed-port: 7890
allow-lan: false
bind-address: "127.0.0.1"
mode: rule
log-level: info
ipv6: false

proxies:
  - name: "自建VPS-美国住宅分流"
    type: vless
    server: 域名
    port: 443
    uuid: "xray生成的uuid"
    network: xhttp
    tls: true
    servername: 域名
    client-fingerprint: chrome
    alpn:
      - h2
    xhttp-opts:
      path: "xhttp路径"
      mode: auto

proxy-groups:
  - name: "节点选择"
    type: select
    proxies:
      - "自建VPS-美国住宅分流"

rules:
  - MATCH,节点选择

```



# 十一、测试代理及美国住宅 IP 分流

## 10.1 测试代理是否连接成功

在 v2rayN 中启动系统代理。

浏览器访问：

```
https://www.google.com
https://www.chatgpt.com
```

如果均能正常访问，说明基础代理链路已经建立。

## 10.2 测试 AI 网站住宅 IP

访问：

```
https://ipinfo.io
```

由于前面已经设置了 `ipinfo.io` 走美国住宅 SOCKS5，所以这里显示的出口 IP 应该是美国住宅 IP。

也可以通过：

```
https://whoer.net
```

进行检查。

## 10.3 测试普通网站 VPS 出口

访问一个没有配置到住宅 SOCKS5 规则的普通网站。

检查其出口 IP，应当是 RackNerd VPS 的公网 IP。

## 10.4 测试分流结果

| 测试网站   | 预期出口        |
| ---------- | --------------- |
| ChatGPT    | 美国住宅 IP     |
| Claude     | 美国住宅 IP     |
| Gemini     | 美国住宅 IP     |
| Perplexity | 美国住宅 IP     |
| Grok       | 美国住宅 IP     |
| Midjourney | 美国住宅 IP     |
| ipinfo.io  | 美国住宅 IP     |
| 普通网站   | RackNerd VPS IP |

如果某个 AI 网站显示 VPS IP，需要检查域名规则是否覆盖该网站实际使用的域名，以及客户端 DNS 和 Xray 路由情况。

# 十二、常用维护命令

## 查看 Xray 状态

```
systemctl status xray --no-pager
```

## 查看 Xray 日志

```
journalctl -u xray -n 100 --no-pager
```

## 实时查看 Xray 日志

```
journalctl -u xray -f
```

## 重启 Xray

```
systemctl restart xray
```

## 检查 Xray 配置

```
xray run -test -config /usr/local/etc/xray/config.json
```

## 查看 Caddy 状态

```
systemctl status caddy --no-pager
```

## 查看 Caddy 日志

```
journalctl -u caddy -n 100 --no-pager
```

## 重载 Caddy

```
caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile

systemctl reload caddy
```

## 检查监听端口

```
ss -lntp
```

# 十三、常见问题排查

## 12.1 浏览器提示无法连接

检查：

```
systemctl status xray --no-pager

systemctl status caddy --no-pager

ss -lntp | grep -E ':(80|443|10000)\b'
```

重点检查服务是否正常启动。

## 12.2 TLS 证书申请失败

检查：

```
getent ahostsv4 xxx.xx.com(域名)

ufw status

journalctl -u caddy -n 100 --no-pager
```

确认 DNS 正确，80/443 端口可以从公网访问。

## 12.3 Xray 启动失败

检查配置：

```
xray run -test -config /usr/local/etc/xray/config.json
```

检查日志：

```
journalctl -u xray -n 100 --no-pager
```

## 12.4 能连接代理，但住宅 IP 不生效

重点检查：

1. SOCKS5 地址是否正确。
2. SOCKS5 端口是否正确。
3. SOCKS5 用户名和密码是否正确。
4. Xray 是否成功连接 SOCKS5。
5. 路由规则是否覆盖目标域名。
6. 是否存在客户端 DNS 或路由规则导致的匹配问题。

# 十四、最终部署检查清单

- 

  VPS 系统更新完成

- 

  BBR 已开启

- 

  防火墙已放行 SSH、80、443

- 

  DNS 指向当前 VPS

- 

  Xray 安装完成

- 

  UUID 已生成并保存

- 

  美国住宅 SOCKS5 已配置

- 

  Xray 分流规则已配置

- 

  Xray 配置测试通过

- 

  Xray 服务正常运行

- 

  Caddy 安装完成

- 

  Caddy TLS 证书申请成功

- 

  Caddy 反向代理配置完成

- 

  XHTTP 路径一致

- 

  v2rayN 节点配置完成

- 

  客户端成功连接

- 

  AI 网站出口为美国住宅 IP

- 

  普通网站出口为 VPS IP

## 十五、参考资料

- Xray 官方项目：https://github.com/XTLS/Xray-core
- Xray 官方安装脚本：https://github.com/XTLS/Xray-install
- Xray 官方配置文档：https://xtls.github.io/config/
- Xray XHTTP 传输文档：https://xtls.github.io/config/transports/xhttp.html
- Caddy 官方安装文档：https://caddyserver.com/docs/install
- Caddy 反向代理文档：https://caddyserver.com/docs/caddyfile/directives/reverse_proxy

**部署完成后的目标：**

电脑只需要连接 v2rayN 的 `xxxxx.com:443` 节点，即可通过 Xray 自动分流：AI 相关网站走美国住宅 SOCKS5，其他流量走 RackNerd VPS 直连。