# 局域网 DNS

给局域网里的固定 IP 一个可记忆的域名。用一台常开的 Linux 主机运行 `dnsmasq`，路由器继续负责 DHCP，只把 DNS 指向这台主机。

> 实测环境：Ubuntu Server 26.04.1 LTS，dnsmasq 2.92，系统使用 systemd-resolved。
>
> 本机实例的取值和当前记录在 `local/instance.md`（不入库），私有层约定见 [`local/README.md`](local/README.md)。正文一律使用占位符。

**范围**：只做“局域网内的名字 → 固定 IP”的解析。不接管 DHCP，不做广告过滤、DoH、DNSSEC，不把 DNS 暴露到公网，不需要 Docker。

---

## 目录

- [0. 先确认前提](#0-先确认前提)
- [1. 原理](#1-原理)
- [2. 占位符](#2-占位符)
- [3. 部署](#3-部署)
- [4. 添加或修改记录](#4-添加或修改记录)
- [5. 验收](#5-验收)
- [6. 排错](#6-排错)
- [7. 干净还原](#7-干净还原)
- [8. 边界与取舍](#8-边界与取舍)

---

## 0. 先确认前提

- 一台常开的 Linux 主机，局域网地址固定。建议在路由器中按 MAC 做 DHCP 地址保留。
- 需要命名的机器/服务 IP 也固定；否则 DNS 记录会很快过期。
- 路由器有管理权限，且 DHCP 页面能设置**首选 DNS、备用 DNS**。
- 53 端口没有被其他服务占用；使用 UFW 时能够添加入站规则。
- 域名空间使用 `.home.arpa`。RFC 8375 把它保留给本地网络使用，公网 DNS 不委托它；它也不是自动搜索域，客户端需要输入完整名字。
- 若 VPN 客户端也要解析内网名字，VPN 网段应能到达这台 DNS 服务器（可选项，本文不部署 VPN）。

如果路由器不能下发自定义 DNS，就无法做到“客户端零配置、统一使用本地 DNS”；本文不展开逐台设备改 DNS 或 hosts 文件的替代方案。

---

## 1. 原理

```
局域网客户端
  │  DHCP 下发 DNS = <LAN_IP>
  ▼
<LAN_IP>:53  dnsmasq
  ├─ *.home.arpa      → host-record（本地回答）
  └─ 其他域名         → <ROUTER_IP>
```

四件事：

1. **路由器只负责 DHCP**：地址池、租期、默认网关仍由它管理；不把 DHCP 移到 dnsmasq。
2. **dnsmasq 负责本地名字和转发**：本教程不启用 dnsmasq 的 DHCP，只添加静态 A 记录，其余查询转发给路由器。
3. **只监听局域网地址**：53 端口绑定在 `<LAN_IP>`；Ubuntu 26.04 的 systemd-resolved 继续监听回环地址，不冲突，也不关闭它。
4. **防火墙只放行局域网**：UFW 允许来自 `<LAN_SUBNET>` 的 53/udp、53/tcp；不在路由器上做 53 的端口转发。

两个刻意的取舍：

- **只有一个 DNS 服务器**。服务器停机时，局域网名字和经由它转发的外部解析都会失效。这是“一个小服务”的代价；不要用公共 DNS 当备用，否则部分客户端会绕过内网记录。
- **上游是路由器的 DNS**。不要把路由器的 WAN 口 DNS 改成这台服务器，否则可能形成循环。dnsmasq 用 `no-resolv` + 显式 `server=`，也不要转发到 `127.0.0.53`。

`.home.arpa` 只把名字解析成 IP，**不会带端口**；URL 里该写的端口仍要写。

---

## 2. 占位符

| 占位符 | 含义 | 示例 |
|---|---|---|
| `<ROUTER_IP>` | 路由器的局域网地址，也是上游 DNS | `192.168.50.1` |
| `<LAN_SUBNET>` | 局域网网段 | `192.168.50.0/24` |
| `<LAN_IP>` | 运行 dnsmasq 的主机地址 | `192.168.50.10` |
| `<VPN_SUBNET>` | 需要使用 DNS 的 VPN 网段（可选） | `10.8.0.0/24` |
| `<NAME>` | 要添加的主机名 | `nas` |
| `<RECORD_IP>` | 名字指向的固定局域网 IP | `192.168.50.50` |

真实取值和当前记录见 `local/instance.md`（不入库）。

---

## 3. 部署

### 3.1 预检

```bash
sudo systemctl is-active systemd-resolved
sudo ss -lunt '( sport = :53 )'
sudo ufw status verbose
```

- Ubuntu 26.04 上 systemd-resolved 通常在 `127.0.0.53/54` 上监听；这是正常的。**不要为了安装 dnsmasq 关闭它。**
- 如果已经有服务占用 `<LAN_IP>:53`，先确认它是什么并停止它，或者换一个可用的主机地址，不要直接覆盖。
- 看现有 UFW 规则，后面只补 DNS 需要的规则，不改动无关规则。

### 3.2 安装

```bash
sudo apt update
sudo apt install -y --no-install-recommends dnsmasq
```

`--no-install-recommends` 避免引入不需要的推荐包。只需要 `dnsmasq` 与 `dnsmasq-base`，不要顺手安装 AdGuard Home、Pi-hole 或 Docker。

安装后服务可能已经以默认配置启动；等写好配置再重启即可。

### 3.3 写配置

```bash
sudo tee /etc/dnsmasq.d/lan-dns.conf >/dev/null <<'EOF'
no-resolv
server=<ROUTER_IP>
local=/home.arpa/
listen-address=<LAN_IP>
bind-interfaces

host-record=<NAME>.home.arpa,<RECORD_IP>,300
EOF
```

每行含义：

| 配置 | 作用 |
|---|---|
| `no-resolv` | 不读取 `/etc/resolv.conf`，避免把本机回环 resolver 当成上游 |
| `server=<ROUTER_IP>` | 非本地域名统一转发给路由器的 DNS |
| `local=/home.arpa/` | `home.arpa` 下的名字只在本地处理，不外送 |
| `listen-address=<LAN_IP>` | 只监听局域网地址 |
| `bind-interfaces` | 只绑定上面的地址，和 systemd-resolved 共存 |
| `host-record=...` | 静态 A 记录，格式为“名字,IP,TTL”；每行一个 |

- 文件名不是硬性规定；本文使用 `lan-dns.conf`。Ubuntu 的 dnsmasq 服务默认加载 `/etc/dnsmasq.d/*.conf`。
- 不写 `dhcp-range`，所以不会提供 DHCP。
- 不写通配符；需要哪个名字就写哪行，范围明确、好排查。

### 3.4 检查并启动

```bash
sudo dnsmasq --test
sudo systemctl enable --now dnsmasq
sudo systemctl restart dnsmasq
systemctl is-active dnsmasq
sudo ss -lunt '( sport = :53 )'
```

预期：

- `dnsmasq --test` 输出 `syntax check OK`
- `systemctl is-active dnsmasq` 输出 `active`
- 53 端口上有 `127.0.0.53/54`（systemd-resolved）和 `<LAN_IP>:53`（dnsmasq），**不应有 `0.0.0.0:53` 被 dnsmasq 占用**

如果启动失败，先看日志：

```bash
sudo journalctl -u dnsmasq -n 30 --no-pager
```

### 3.5 防火墙

以 UFW 为例：

```bash
sudo ufw allow from <LAN_SUBNET> to any port 53 proto udp
sudo ufw allow from <LAN_SUBNET> to any port 53 proto tcp
sudo ufw status verbose
```

如果 VPN 客户端也要解析内网名字，且现有 UFW 规则还没有覆盖 VPN 网段，再加：

```bash
sudo ufw allow from <VPN_SUBNET> to any port 53 proto udp
sudo ufw allow from <VPN_SUBNET> to any port 53 proto tcp
```

- 如果 VPN 已经有一条“允许该接口的所有入站”的规则，53 已经被覆盖，不要重复添加。
- 只允许局域网/VPN，**不要**把 53 端口转发到公网，也不要用 DMZ。

### 3.6 修改路由器 DHCP

在路由器的 DHCP 服务器页面设置：

| 字段 | 值 |
|---|---|
| 首选 DNS 服务器 | `<LAN_IP>` |
| 备用 DNS 服务器 | `<LAN_IP>` |
| 地址池、租期、网关 | 保持不变 |
| WAN 口 DNS | 保持原样，不要改成这台服务器 |

两个 DNS 字段都填服务器地址。若把备用留成 `0.0.0.0` 或留空，有些固件仍会把默认上游 DNS 作为备用下发给客户端，部分客户端就可能绕过本地名字解析。

保存后，客户端需要重新获取 DHCP 租约（重新连接网络即可）。租期较长时，旧租约可能不会立刻更新。

### 3.7 验证

先在服务器上直接查 DNS，不依赖客户端的 DNS 配置：

```bash
dig @<LAN_IP> <NAME>.home.arpa +short
dig @<LAN_IP> +tcp <NAME>.home.arpa +short
dig @<LAN_IP> example.com +short
```

预期：

- 前两条返回 `<RECORD_IP>`（UDP 和 TCP 都通）
- 第三条返回公网解析结果，说明上游转发正常

再从客户端确认默认解析：

```bash
nslookup <NAME>.home.arpa
```

`nslookup` 输出里的 `Server` 应为 `<LAN_IP>`，结果应为 `<RECORD_IP>`。如果客户端仍显示其他 DNS 服务器，先看[排错](#6-排错)，不要先怀疑 DNS 记录。

---

## 4. 添加或修改记录

目标 IP 应先保持稳定（在路由器里按 MAC 做地址保留）。然后追加一行 `host-record`：

```bash
echo 'host-record=<NAME>.home.arpa,<RECORD_IP>,300' | sudo tee -a /etc/dnsmasq.d/lan-dns.conf
sudo dnsmasq --test
sudo systemctl restart dnsmasq
dig @<LAN_IP> <NAME>.home.arpa +short
```

说明：

- 每行一条记录；多做几条就多写几行，最后统一重启一次。
- 修改 IP、删除记录也是编辑这个文件，然后 `dnsmasq --test` + `systemctl restart dnsmasq`。
- 用 `restart`，不要只依赖 `reload`：`host-record` 写在配置文件里，配置修改需要重新启动服务才会重新读取。
- 添加记录不需要改路由器；只有 DNS 服务器地址本身变化时才需要动 DHCP。

---

## 5. 验收

- [ ] `dnsmasq` 为 enabled、active
- [ ] dnsmasq 只监听 `<LAN_IP>:53`，没有占用 `0.0.0.0:53`
- [ ] 服务器上用 `dig @<LAN_IP>` 能解析本地名字，UDP/TCP 都通
- [ ] 服务器上经该 DNS 能解析公网名字
- [ ] 局域网客户端从 DHCP 拿到 `<LAN_IP>` 作为 DNS，默认 `nslookup` 能解析本地名字
- [ ] UFW 只对局域网（和可选 VPN）放行 53，没有开放 WAN
- [ ] 新增/修改一条记录后，按“改配置 → test → restart → dig”流程能验证
- [ ] 清楚如何关闭服务、移除配置、删除防火墙规则、恢复路由器 DHCP DNS

---

## 6. 排错

- **`dig @<LAN_IP>` 成功，但客户端默认解析失败**  
  先确认客户端实际拿到的 DNS 是 `<LAN_IP>`。重新获取 DHCP 租约；检查路由器是否保存了首选和备用 DNS 两项；检查 UFW 是否放行客户端所在网段。`dig` 是直连指定 DNS，成功只能说明服务端正常。
- **服务起不来或 53 端口占用**  
  `sudo systemctl status dnsmasq`、`journalctl -u dnsmasq`、`ss -lunt '( sport = :53 )'`。通常是绑定了 `0.0.0.0` 或别的服务占用了 53。必须只绑定 `<LAN_IP>`，不要把 systemd-resolved 直接停掉。
- **`dnsmasq --test` 通过但记录不生效**  
  确认配置文件确实在 `/etc/dnsmasq.d` 且被加载；确认使用了 `restart` 而不是只 `reload`；客户端是否有旧缓存，可重新查询或等待 TTL 到期。
- **只写短名字（如 `nas`）失败**  
  没有搜索域时只认完整域名，使用 `<NAME>.home.arpa`。路由器若提供“默认域名/搜索域”选项，可另配；本教程不依赖它。
- **公网域名也不解析**  
  查 `server=<ROUTER_IP>`、路由器本身的 DNS，以及 dnsmasq 日志。转发链是“客户端 → dnsmasq → 路由器”，任一环失败都不行。
- **解析出现循环或本机解析异常**  
  确认有 `no-resolv`、`server=<ROUTER_IP>`，且没有把路由器的 WAN 口 DNS 改成服务器地址。不要让上游再指回 `127.0.0.53`。

---

## 7. 干净还原

先恢复路由器，再停服务：

1. **路由器 DHCP**：把首选和备用 DNS 改回原来的值（通常是 `0.0.0.0` 或留空），保存；让客户端重新获取租约。
2. **服务器**：

```bash
sudo systemctl disable --now dnsmasq
sudo rm /etc/dnsmasq.d/lan-dns.conf
sudo ufw delete allow from <LAN_SUBNET> to any port 53 proto udp
sudo ufw delete allow from <LAN_SUBNET> to any port 53 proto tcp
```

如果添加过 VPN 规则，也一并删除：

```bash
sudo ufw delete allow from <VPN_SUBNET> to any port 53 proto udp
sudo ufw delete allow from <VPN_SUBNET> to any port 53 proto tcp
```

3. 如果 `dnsmasq` 是这次专门安装的，可以卸载：

```bash
sudo apt remove --purge dnsmasq dnsmasq-base
```

若系统原本已有 `dnsmasq` 或别的包依赖它，不要卸载，只停服务、删掉本文添加的配置和防火墙规则。

本方法没有修改 systemd-resolved，也没有改写 `/etc/resolv.conf`；还原后用 `resolvectl status` 或实际查询确认外部解析仍正常即可。

---

## 8. 边界与取舍

- **只适合固定 IP**：这是静态名字解析，不是动态 DNS 注册服务。机器换 IP 后要更新记录。
- **只覆盖局域网**：不对外提供解析，不做公网 DNS；53 端口不映射到 WAN。
- **只有一个服务器**：没有冗余；服务器离线时本地名字不可用。需要高可用时再单独设计，不要在最小方案中预先堆组件。
- **不提供 DHCP**：地址和租期仍由路由器管理；如果要自动把 DHCP 主机名转为 DNS，需要另做 DHCP/DNS 集成。
- **没有过滤和加密 DNS**：不做广告拦截、DNSSEC、DoH。需要这些功能时是另一个项目，不要混进这个最小解析服务。
- **客户端必须实际使用这台 DNS**：内网名字只会由这台 DNS 回答；如果客户端没有使用它，自然解析不到。客户端为什么没有使用它（DHCP、手动 DNS、其他本机设置）属于客户端配置问题，按实际环境排查；本机实例的情况记录在 `local/instance.md`，不写入本教程。
- **`.home.arpa` 不是搜索域**：除非路由器额外下发搜索域，否则使用完整名字。

---

## 参考

- [RFC 8375 — Special-Use Domain 'home.arpa'](https://www.rfc-editor.org/rfc/rfc8375)
- [dnsmasq 手册](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
- [systemd-resolved 手册](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
- 相关教程：[dorm-server](https://github.com/SiriLee/dorm-server)、[dorm-wireguard](https://github.com/SiriLee/dorm-wireguard)

## 变更日志

- 2026-12-17：初版。
