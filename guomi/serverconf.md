按你目前生成脚本里的 `server.conf`，各项作用如下。以下说明以当前源码为准。

**监听、网卡和容量配置：**

| 配置 | 作用 |
|---|---|
| `listen=192.168.1.144` | 服务端控制连接绑定的本机 IPv4 地址。客户端连接这个地址。 |
| `port=14433` | TLCP 控制连接的 TCP 监听端口，用于握手、认证、协商和会话控制。 |
| `tun=hvpn0` | 服务端用于读写 VPN 内层 IP 数据包的 TUN 网卡，需提前创建并启用。 |
| `workers=4` | 数据处理 worker 数量，允许 `1～16`。也决定独立数据通道使用的端口数量。 |
| `max_connections=64` | 全服务器连接容量上限，不是每个 worker 64 个；允许 `1～256`。实际准入还受其他限额约束。 |
| `gateway_id=…` | 网关标识，用于日志、审计和网关身份区分，不是网关 IP。当前允许字母、数字、空格、下划线和连字符，最多 48 字符，首尾不能有空格。 |
| `state_directory=/var/lib/hvpn` | 保存服务端状态、审计文件及管理 socket 等运行数据的目录，需允许 `hvpn` 用户访问。 |
| `mtu=1400` | VPN 内层 IPv4 包的 MTU，允许 `576～1400`。需要与预建 TUN 的 MTU 一致，不是物理网卡的 MTU。 |

**国密证书配置：**

| 配置 | 作用 |
|---|---|
| `ca=/etc/hvpn/pki/ca.crt` | TLCP 证书验证使用的可信 CA 文件，包括验证客户端证书；也参与本机凭据的启动检查。 |
| `crl=/etc/hvpn/pki/ca.crl` | 证书吊销列表，用于拒绝被吊销的证书。 |
| `sign_cert=/etc/hvpn/pki/server_sign.crt` | 服务端国密签名证书，用于身份认证和握手签名。 |
| `sign_key=/etc/hvpn/pki/server_sign.key` | 签名证书对应的私钥。 |
| `enc_cert=/etc/hvpn/pki/server_enc.crt` | 服务端国密加密证书，用于 TLCP 双证书机制中的加密/密钥协商。 |
| `enc_key=/etc/hvpn/pki/server_enc.key` | 加密证书对应的私钥。 |

这里填写的是**安装后的目标路径**。源目录里的 `client-ca.crt`、`server-sign.crt` 等名称由生成脚本映射过来。私钥安装为 `hvpn:hvpn 0600`。

**数据通道与会话配置：**

| 配置 | 作用 |
|---|---|
| `udp_base_port=14444` | 启用可选 UDP 数据通道，并设置 worker 的 UDP 起始端口。4 个 worker 对应 `14444～14447/UDP`。省略或设置为 `0` 会禁用 UDP。 |
| `udp_advertise=192.168.1.144` | 通告给客户端的 UDP 数据通道地址，必须是客户端可达的地址。存在 NAT 时可能与绑定地址不同。 |
| `direct=true` | 兼容旧配置的字段。当前只接受 `true`，旧认证代理已移除；它不表示绕过认证或启用客户端直连。 |
| `data_idle_timeout_ms=720000` | 数据通道空闲超时，单位毫秒，当前为 **12 分钟**。设置为 `0` 可关闭数据空闲超时，但心跳等其他会话检查仍然存在。 |
| `reauth_interval_ms=0` | 关闭定时重新认证。**不会关闭首次认证，也不会关闭会话总时长限制或数据密钥更新。** |

还有一个模板中没写出来的默认值：独立 TLCP 数据通道的 `data_base_port` 默认是 **4450**，所以 4 个 worker 使用 **4450～4453/TCP**。`14433/TCP` 是控制端口，不是所有数据流量都走它。

**控制中心、授权和转发配置：**

| 配置 | 作用 |
|---|---|
| `resource_provider=control_center` | 从控制中心获取会话 VIP、路由、DNS 等资源，不使用本地地址池。此模式不能配置 `gateway/pool_first/pool_last`。 |
| `snat=masquerade` | 对从 TUN 转发到外部接口的 IPv4 流量做源地址转换，内网目标看到服务器出口 IP，通常无需额外配置 VPN 地址的回程路由。不会自动放行防火墙。 |
| `connection_plan_file=/etc/hvpn/connection-plan.conf` | 本机连接策略文件，定义策略版本和访问规则。控制中心模式下，实际授权会结合控制中心返回的路由范围与本机规则计算。 |
| `verify_control_center_ca_file=false` | 关闭服务端访问控制中心 HTTPS 时的证书链和主机名校验。连接仍加密，但不验证控制中心身份。**不影响客户端与 VPN 服务端之间的 TLCP 证书校验。** |
| `skip_dns=true` | 忽略控制中心返回的 DNS，不把这些 DNS 配置加入会话计划。它不表示禁止客户端发送 DNS 流量。 |

你生成的 `connection-plan.conf`：

```ini
policy_version=1
mode=full
rule=allow,any,0.0.0.0/0,0,0
```

表示本机策略版本为 `1`，使用 full 模式，本机规则允许所有目标和协议。但在控制中心模式下，**最终路由与允许范围仍受控制中心下发资源约束**，并不意味着无条件授权整个网络。

`session_lifetime_ms` 默认是 **3600000（1 小时）**, 设为0关闭这个限制。因此即使 `reauth_interval_ms=0`，会话也不是永久有效。
    absolute_expiry 表示 VPN 会话达到最大存活时间，即session_lifetime_ms到期，服务端主动断开

