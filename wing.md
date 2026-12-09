# Wing

Wing 是单实例代理脚本：按域名名单分流流量，接管方式可选 TUN、redir、系统 PAC / SOCKS 或仅输出 SOCKS 环境变量。脚本使用设备上已有的客户端，不负责安装依赖、开机自启或进程守护。

## 支持与选择

| 协议 | 客户端及选择规则 | 建议 |
| --- | --- | --- |
| SS | 脚本先检查 Shadowsocks Rust 的 `sslocal`，否则使用 `ss-local` / `ss-redir`；本地模式缺少上述客户端时可回退 `ssr-client`，路由器缺少 SS 客户端时尝试 `ssr-redir`；`tun` 模式由 sing-box 出站 | 通用选择，建议使用 AEAD 加密 |
| SSR | 本地模式先检查 `ssr-client`，否则使用 `ssr-local`；路由器使用 `ssr-redir` | 兼容旧节点时使用 |
| Trojan | `trojan` | 已有 Trojan 节点时使用 |
| VMess、VLESS | sing-box 或 Xray；VLESS Reality 优先 Xray，其余优先 sing-box，配置检查失败会尝试另一个 | 新节点优先考虑 VLESS；VMess 用于兼容已有节点 |
| Hysteria 2、TUIC | sing-box | 网络允许 UDP 时可考虑；实际速度取决于设备和线路 |
| AnyTLS | 支持 AnyTLS 的 sing-box 版本 | 使用 AnyTLS 节点时选择 |
| SOCKS5 | 直接使用上游；路由器还需 `ipt2socks` 转接 | 连接已有 SOCKS5 服务时使用 |

一般可安装 sing-box：一个客户端可覆盖多种协议；需要 VLESS Reality 时可同时安装 Xray。路由器 DNS 分流方式由 `WING_DNS` 选择，见下文；默认仅转发名单域名，优先使用支持过滤的 chinadns-ng。表中的检查顺序是脚本现有行为，不代表性能高低；性能需要在目标设备上测试。

VMess 支持 Base64 编码 JSON 格式，解析需要 `jsonfilter` 或 `jq`。VMess/VLESS 的 TCP、WebSocket、gRPC、HTTP Upgrade 和 TLS 参数支持以脚本实际映射为准；VLESS 还支持 Reality。Hysteria 2 支持 Salamander 混淆。不是所有分享链接参数、传输方式或客户端版本都受支持；`sslocal` 在路由器上必须编译包含 `redir` 功能。

上游 SOCKS5 仅支持无认证连接。节点服务器地址支持域名、IPv4 和 `[IPv6]` 字面量。部分特殊字符、插件参数、SS/SSR 编码形式不保证兼容；使用传统 SS/SSR 命令行客户端时密码不要包含空格。Trojan、sing-box 与 Xray 的 TLS 配置默认开启证书验证，如需跳过可在分享链接中添加 `allowInsecure=1`（或 `insecure=1`）。Reality 使用自己的公钥验证机制。

SS / SSR 分享数据若使用包含 `-` 或 `_` 的 URL-safe Base64，在部分系统上可能解码失败；VMess 会转换这两个字符。SS 用户信息采用明文格式时，空密码会被误判为 Base64 格式，无法正确解析。

## OpenWrt 编译依赖

软件包名称取决于固件、版本和 feeds；以下是 OpenWrt / ImmortalWrt 常见包名，不要求把所有可选内核都编进固件。

| 用途 | 软件包或要求 |
| --- | --- |
| VMess 分享链接解析 | `jsonfilter` 或 `jq` |
| DNS | 名单转发需要带 `ipset` 或 `nftset` 的 dnsmasq，以及 `chinadns-ng`、`dns2tcp` 或 `dns-forwarder` 之一；全量模式需要 `chinadns-ng` 和 ipset |
| nftables 路径 | `nftables`（或发行版对应的 `nftables-nojson` / `nftables-json`）及 `kmod-nft-core`、`kmod-nft-nat` 等匹配当前内核的模块 |
| iptables / ipset 路径 | `iptables` 或 `iptables-nft`、`ipset`、`kmod-ipt-ipset`，以及 `kmod-ipt-nat` 等支持 IPv4 `set`、`REDIRECT` 和 `REJECT` 的模块 |
| 客户端 | 按需选择 `sing-box`、`xray-core`、`shadowsocks-rust-sslocal`、提供 `ss-local` / `ss-redir` 的 Shadowsocks libev、提供 `ssr-local` / `ssr-redir` 的 SSR 客户端、`trojan` |
| SOCKS5 透明转接 | `ipt2socks`，仅路由器使用上游 SOCKS5 时需要 |

北大镜像按固件版本、目标平台和软件包架构提供目录，入口见文末。

依赖关系应由同一固件的构建系统解析。官方 OpenWrt 与 ImmortalWrt feeds 的包集合不同；例如北大镜像的 24.10.4 官方 OpenWrt 软件源中有 `sing-box`、`xray-core`，但没有 `chinadns-ng`、`dns2tcp`、`ipt2socks` 和 `shadowsocks-rust-sslocal`；对应 ImmortalWrt 软件源中有这些包。老固件或其他架构可能不同，缺少的客户端需要兼容该固件的 feed 或自行编译。**不要跨固件、版本或内核混装内核模块。**

## 已有 OpenWrt 安装

以下一段命令适用于已取得管理权限、使用 `opkg` 且现有官方 OpenWrt / ImmortalWrt 软件源与固件版本及架构匹配的设备。它临时将已有官方 feed 改用北京大学镜像，安装基础依赖和 sing-box，并在源中可用时安装一个 DNS 转发程序；不改写设备原有 feed 文件。设备须事先具有带 `ipset` 或 `nftset` 的 dnsmasq 和相应防火墙模块。

```sh
pku_dir=$(mktemp -d /tmp/wing-pku.XXXXXX) || exit 1
for f in /etc/opkg/*.conf; do
    [ -f "$f" ] || continue
    sed -e 's#https\?://downloads.openwrt.org/#https://mirrors.pku.edu.cn/openwrt/#g' \
        -e 's#https\?://downloads.immortalwrt.org/#https://mirrors.pku.edu.cn/immortalwrt/#g' "$f" |
        awk '$1 !~ /^src/ || $3 ~ /^https?:\/\/mirrors[.]pku[.]edu[.]cn\//' > "$pku_dir/${f##*/}"
done
OPKG_CONF_DIR=$pku_dir opkg update &&
OPKG_CONF_DIR=$pku_dir opkg install jsonfilter sing-box && {
    dns_pkg=$(OPKG_CONF_DIR=$pku_dir opkg list | awk '$1 == "chinadns-ng" || $1 == "dns2tcp" {print $1; exit}')
    if [ -n "$dns_pkg" ]; then OPKG_CONF_DIR=$pku_dir opkg install "$dns_pkg"
    else echo '软件源缺少 chinadns-ng 和 dns2tcp，请安装与固件兼容的 DNS 转发程序。' >&2; exit 1; fi
}
```

此命令不安装所有可选客户端或 `ipt2socks`，需要时按上表从**同一套匹配固件的源**安装。官方 OpenWrt 源可能缺少 DNS 转发程序，出现提示后必须自行提供兼容程序，不能认为安装已完成。已安装的 `dnsmasq` 与 `dnsmasq-full` 可能冲突，替换前须确认设备可恢复网络。

## 小米路由器

小米原厂固件所需的预编译依赖在 [`miwifi/wing/`](miwifi/wing)。以下命令将依赖放入 `/data/wing`，并从本项目的 `main` 分支下载 Wing；预编译依赖为 ARM64，使用前须确认固件兼容。

```sh
(
    mkdir -p /data/wing || exit 1
    for f in chinadns-ng dns-forwarder ipt2socks libsodium.so.23 libudns.so.0 ss-redir ssr-redir trojan; do
        curl -fL "https://yonsm.github.io/OponWrt/miwifi/wing/$f" -o "/data/wing/$f" || exit 1
    done
    curl -fL https://yonsm.github.io/OponWrt/wing/usr/bin/wing -o /data/wing/wing || exit 1
    chmod +x /data/wing/wing /data/wing/chinadns-ng /data/wing/dns-forwarder /data/wing/ipt2socks /data/wing/ss-redir /data/wing/ssr-redir /data/wing/trojan
)
```

小米固件若支持将 `firewall` 的 include 路径作为整条命令执行，可沿用仓库的 UCI 配置方式；先设置 `WING_URL`，再执行：

```sh
uci set firewall.wing=include
uci set firewall.wing.type=script
uci set "firewall.wing.path=/data/wing/wing $WING_URL"
uci set firewall.wing.enabled=1
uci commit firewall
```

标准 OpenWrt `fw3` 的 include 路径要求是真实文件，不支持在路径中附加参数；上述 UCI 写法是否生效取决于小米固件的实现。

使用 APK 包管理器的固件不能直接套用上述 OpenWrt `opkg` 命令。

## 桌面依赖

Linux 需要 Bash。VMess 另需 `jq` 或 `jsonfilter`。客户端须在 `PATH` 中；`tun` 模式另需 sing-box 和 `sudo` 权限。路由器专用的 `ipt2socks`、dnsmasq 和防火墙模块不用于桌面模式。

## 接管方式和分流

`WING_MODE` 决定接管方式，`WING_RULE` 决定哪些流量走代理。两者都不区分大小写，填错会报错退出，不会静默回退。

| `WING_MODE` | 路由器 | macOS / Linux |
| --- | --- | --- |
| `auto`（默认，留空同此） | `red` | 有 sing-box 且能提权时 `tun`，否则 macOS 用 `pac`、Linux 用 `soc` |
| `tun` | 降级为 `red` | sing-box 建立 TUN 接管全部 IPv4 流量，无 sing-box 报错 |
| `red` | nftables 或 iptables/ipset 重定向，仅路由器 | 报错 |
| `pac` | 报错 | macOS 设置系统 PAC；Linux 在当前目录生成 `gfwlist.pac`，需应用自行加载 |
| `sys` | 报错 | macOS 设置系统 SOCKS 代理；Linux 报错 |
| `soc` | 报错 | 只输出 `ALL_PROXY` 设置，不改系统配置 |

`WING_RULE` 取值 `gfw`（默认，留空同此）、`all`、`chn`、`dir`；目前实现 `gfw`（仅代理名单内域名）与 `all`（仅 `tun` 模式支持，除内网 IP 外全流量走代理、DNS 默认走远端），`chn` / `dir` 会报错退出。

`WING_AI_URL` 可指定第二个节点，将主流 AI 服务域名（Gemini / AI Studio / Antigravity、OpenAI / ChatGPT、Claude、Grok、Perplexity、Cursor、Copilot、Poe 等）单独分流到 `ai` 出站，需要 sing-box 且仍须提供主节点，支持 `tun`、`red`、`pac`、`sys` 等模式。`WING_AI_DOMAINS` 用逗号分隔自定义 AI 域名（默认覆盖内置列表）；以 `+` 开头（如 `+foo.com,bar.com`）则在内置列表基础上追加；在 `pac` / `red` 模式下，不在 `gfwlist` 内的自定义域名不会进入 sing-box（`tun` / `sys` 无此限制）。

**TUN** 用 sing-box 建立 TUN 设备并劫持 DNS：`gfw` 模式下名单域名走节点、其余用本地解析器，命中名单走代理，内网和其余流量直连；`all` 模式下 DNS 默认走节点，除内网地址外全部走代理。PAC、TXT 和 dnsmasq CONF 三种名单都能提取域名并转换成规则集。SS、Trojan、VMess、VLESS、Hysteria2、TUIC、AnyTLS 和上游 SOCKS5 都通过 sing-box 出站；SSR 没有对应出站，TUN 或 `WING_AI_URL` 下不支持。TUN 需要 root，脚本会用 `sudo` 重新执行自身；它没有 `pause` / `resume`，只能 `stop` / `start`。

**red** 是路由器原有的透明代理路径，只处理命中名单地址集合的 IPv4 TCP，命中集合的 UDP/443 会被拒绝，以便客户端改用 TCP。

`WING_NETWORK` 可指定 macOS 的网络服务。Linux 不能替父 shell 修改环境，`soc` 只输出 `ALL_PROXY` 设置。

macOS 的 `pause` / `resume` / `stop` 会先查系统现状，只撤销 PAC URL 为 `http://127.0.0.1/gfwlist.pac` 或 SOCKS 服务器为 `127.0.0.1` 的设置，不会关闭其他程序设置的代理，也不必重复提供启动时的 `WING_MODE`。

## 运行和分流规则

将 Wing 放入 `PATH` 并配置节点后，使用 `start`、`restart`、`pause`、`resume`、`stop` 管理；节点可通过 `WING_URL` 提供。再次执行 `start` 或 `restart` 都会先自动清理旧实例再启动。`status` 跟随日志，并非健康检查；`status 2`、`status t`、`status s`、`status y` 分别查看转接日志、规则、地址集合和系统日志。`-v0/-v1` 前台运行，`-v2/-v3` 后台写日志，`-v4/-v5` 后台运行。

| 平台 | 默认名单 / 行为 |
| --- | --- |
| OpenWrt | `/etc/gfwlist.conf` 存在时优先使用，否则使用 `/etc/gfwlist.txt` |
| 小米原厂模式 | `/data/wing/gfwlist.conf` 存在时优先使用，否则使用 `/data/wing/gfwlist.txt` |
| macOS | `/Library/WebServer/Documents/gfwlist.pac` |
| Linux | 默认不生成名单；`pac` 模式使用当前目录的 `gfwlist.pac` |

`tun` 模式从当前名单提取域名，生成 `/tmp/wing-rule.json` 作为 sing-box 规则集；名单更新后重新 `start` 即可重建。

路由器可用 `WING_GFW_LIST` 指定名单。自定义 CONF 的完整路径必须包含 `gfwlist`，TXT 自动生成的 CONF 路径也一样，否则停止时无法清理 DNS 引用。

### DNS 分流

`WING_DNS` 不设置、留空与 `0` 相同。偶数档过滤名单 AAAA，奇数档不过滤；`2`、`3` 的非名单查询改用 `WING_DNS_SERVER`。路由器上 `2`、`3` 会交给 chinadns-ng 全量分流，**这不表示所有流量走代理**。

| `WING_DNS` | DNS 接管范围 | 过滤 |
| --- | --- | --- |
| `0`（默认，留空同此） | 仅名单域名 | 尽可能过滤 AAAA、HTTPS/SVCB |
| `1` | 仅名单域名 | 不过滤 |
| `2` | 全量交给 chinadns-ng，名单走可信上游，其余走国内上游 | 过滤 AAAA；支持时过滤 HTTPS/SVCB |
| `3` | 与 `2` 相同 | 不过滤 |

- **默认 `0`**：dnsmasq 仅将名单查询转发给 Wing，其他查询仍按原有 dnsmasq 配置处理。优先使用 chinadns-ng 过滤；不可用时依次尝试 dns2tcp、dns-forwarder，并警告过滤未生效；都不可用则报错。
- **`1`**：范围与 `0` 相同，但不增加过滤；按 chinadns-ng、dns2tcp、dns-forwarder 的顺序选择可用程序。
- **`2`、`3`**：所有 DNS 查询均经 chinadns-ng，名单域名走可信上游 `tcp://8.8.8.8`，其余走国内上游；两档都需要 chinadns-ng 和 ipset。`2` 过滤，`3` 不过滤。

过滤档位 `0`、`2` 对名单域名的 AAAA 查询启用过滤。chinadns-ng 支持 `--filter-qtype` 时，还过滤 HTTPS（65）和 SVCB（64）查询；该类型过滤作用于**所有经过 chinadns-ng 的查询**，因此在 `2` 档也会影响非名单域名。不支持时会警告。过滤可能影响纯 IPv6 网站或依赖 HTTPS/SVCB 记录的服务，且**不等于完全拦截 IPv6 或 QUIC**：DoH、缓存和硬编码 IP 等仍可能绕过。路由器防火墙仅对命中名单 IPv4 地址集合的 UDP/443 做拒绝。

模式 `2`、`3` 使用 TXT 名单，国内上游由 **`WING_DNS_SERVER`**指定，默认 `223.5.5.5`。不要将它指向路由器自身，以免 DNS 循环。模式 `0`、`1` 优先使用 CONF，TXT 会转换为 CONF；更新当前名单后需重启 Wing 才能应用。

```sh
wing start                                       # 默认 0：仅名单，尽力过滤
WING_DNS=1 wing start                            # 仅名单，不过滤
WING_DNS=2 WING_DNS_SERVER=223.5.5.5 wing start  # 非名单改用指定 DNS，过滤名单 AAAA
WING_DNS=3 wing start                            # 非名单改用指定 DNS，不过滤
```

**macOS TUN 同样受 `WING_DNS` 控制**，但含义按平台落地：

| `WING_DNS` | 名单 DNS | 非名单 DNS | 名单 AAAA |
| --- | --- | --- | --- |
| `0`（默认） | 经节点查可信 DNS | 自动获取时走 `WING_DNS_SERVER`（默认 `223.5.5.5`）；手动配置时沿用原 DNS | 过滤 |
| `1` | 经节点查可信 DNS | 同 `0` | 不过滤 |
| `2` | 经节点查可信 DNS | 强制走 `WING_DNS_SERVER`（默认 `223.5.5.5`） | 过滤 |
| `3` | 经节点查可信 DNS | 强制走 `WING_DNS_SERVER`（默认 `223.5.5.5`） | 不过滤 |

启动 TUN 后，脚本把当前网络服务的系统 DNS 指向 TUN 地址，所有应用的查询都先进入 sing-box 判断：名单域名经节点查可信 DNS，其余默认走 `WING_DNS_SERVER`（`223.5.5.5`），切换 Wi-Fi 或断线重连后无需重启即可继续解析。若在企业内网需要解析私有域名，可设置 `WING_DNS_SERVER=sys` 读取当前网络下发的 DNS（或直接指定内网 DNS IP）。DNS 目标因此和流量走向一致，不再出现“系统拿到污染地址、代理却只按嗅探域名转发错误 IP”的情况。

停止时恢复启动前的系统 DNS；如果期间你手动改过 DNS，则保留你的设置不覆盖。启动失败会回滚 DNS 设置。`1`、`3` 允许名单域名返回 IPv6 地址；默认档过滤名单 AAAA，让不支持 IPv6 出口的节点回退到 IPv4，非名单域名的 IPv6 不受影响。这里的过滤仍不等于完全拦截 IPv6 或 QUIC：应用自带 DoH/DoT、缓存和硬编码地址仍可能绕过。

Linux 的 TUN 和 PAC、系统 SOCKS、仅 SOCKS 模式不统一接管系统 DNS，解析取决于应用和系统。

模式 `0`、`1` 下，脚本仅在系统有 `nft`、dnsmasq 声明 `nftset` 且声明 `no-ipset` 时使用原生 nftables；其他情况选择 `iptables-nft` 或 `iptables` 配合 ipset。现有 CONF 如果与选中的集合类型不一致，脚本会将 `ipset` / `nftset` 规则转换为当前后端。OpenWrt 会修改 `/etc/dnsmasq.conf`，小米原厂模式会写入 `/tmp/dnsmasq.d/wing.conf`，要求该目录已被 dnsmasq 加载。

`red` 模式只处理命中名单地址集合的 IPv4 TCP；命中集合的 UDP/443 被拒绝，以便支持回退的客户端改用 TCP。客户端需要使用路由器 DNS；DoH、缓存、IPv6、硬编码地址和共享 IP 都可能改变分流结果，`tun` 模式同样受 DNS 和共享 IP 影响。脚本还预置少量固定 IPv4 地址。`pause` 只移除流量规则，不停止 DNS；`stop` 和 `restart` 会清理 nftables、iptables / ipset 规则及 Wing 的 DNS 配置，并重启 dnsmasq；重启 dnsmasq 失败时不会启动新客户端。客户端和 DNS 转发程序按进程名终止，可能影响其他同名服务。脚本不检查客户端是否成功启动；失败时可手动执行 `stop` 清理规则。

`update` 下载项目发布的名单，并按目标扩展名生成 TXT、dnsmasq CONF 或 PAC；更新非当前路径不会自动切换当前名单。下载失败会用两条兜底域名替换目标文件并提示重试。PAC 命中域名及其父域时使用 SOCKS5，代理不可用时允许直连；已有 PAC 不会自动随节点或 SOCKS 端口变化而更新。配置、日志和进程参数可能包含节点凭据。

## 相关链接

- 北大镜像：[OpenWrt](https://mirrors.pku.edu.cn/openwrt/releases/) · [ImmortalWrt](https://mirrors.pku.edu.cn/immortalwrt/releases/)
- 小米依赖：[miwifi/wing](https://github.com/Yonsm/OponWrt/tree/main/miwifi/wing)
- 客户端：[sing-box](https://github.com/SagerNet/sing-box/releases) · [Xray](https://github.com/XTLS/Xray-core/releases) · [Shadowsocks Rust](https://github.com/shadowsocks/shadowsocks-rust/releases) · [Trojan](https://github.com/trojan-gfw/trojan/releases) · [Shadowsocks libev](https://github.com/shadowsocks/shadowsocks-libev) · [ShadowsocksR libev](https://github.com/shadowsocksrr/shadowsocksr-libev)
