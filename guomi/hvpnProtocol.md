**HVPN 应用协议**；底层 TLCP 握手、证书交换和加密记录由 Tongsuo 实现。

所有偏移从 **0** 开始，长度单位为**字节**。多字节整数采用**网络字节序，即大端序（BE）**；字符串按声明长度传输，不附加 `\0`。

### 1. 整体封装与版本关系

当前有三类报文：

| 通道 | 封装 | 用途 |
|---|---|---|
| 控制通道 | TCP → 双向 TLCP → HVPN 控制帧 | 协商、认证、配置、心跳、换钥、关闭 |
| 独立 TLCP 数据通道 | 另一条 TCP → 双向 TLCP → HVT4 数据记录 | 绑定会话、传输内层 IPv4 包 |
| UDP 数据通道 | UDP → HVD3 头 + SM4-GCM 密文 + Tag | 端点验证、保活、传输内层 IPv4 包 |

需要区分几个独立的版本字段：

| 字段 | 当前含义 |
|---|---|
| 控制帧 `wire_version=3` | 历史模式，隐式使用 UDP，入口受配置限制 |
| 控制帧 `wire_version=4` | 支持选择独立 TLCP 或 UDP 数据面 |
| 协商 `profile=1` | 本地资源模式 |
| 协商 `profile=2` | 控制中心资源模式 |
| 协商/配置 `schema=1` | 配置结构版本 |
| UDP 报文 `version=3` | UDP 自身的格式版本 |
| UDP 密钥 `key_profile=2` | 当前 Exporter 派生方案 |

**HVPN/4 选择 UDP 后，UDP 报文仍然是 `HVD3/version=3`，不是版本错误。**

TLCP 当前固定使用 `ECC-SM2-SM4-CBC-SM3`，要求双向证书验证和 SM2 签名/加密双证书。控制帧和 HVT4 记录都处于 TLCP 加密内部，普通抓包无法直接看到其明文字段。

实现依据：[TLCP 适配器](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/tlcp/channel.cpp)、[连接逻辑](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/worker/connection.cpp)。

### 2. 控制帧：48 字节公共头

```text
+-----------------------+-------------------------+
| HVPN Header：48 字节  | Payload：0～4096 字节   |
+-----------------------+-------------------------+
```

| 偏移 | 长度 | 字段 | 取值或说明 |
|---:|---:|---|---|
| 0 | 4 | magic | `0x4856504E`，ASCII `HVPN` |
| 4 | 2 | wire_version | `3` 或 `4` |
| 6 | 2 | header_length | 固定 `48` |
| 8 | 2 | type | 控制消息编号 |
| 10 | 2 | reserved | 必须为 `0` |
| 12 | 4 | payload_length | 不含公共头，最大 `4096` |
| 16 | 16 | SID | 会话 ID |
| 32 | 8 | sequence | 本方向控制序号，从 `1` 开始 |
| 40 | 2 | error_code | ERROR 使用，其他消息必须为 `0` |
| 42 | 2 | reserved | 必须为 `0` |
| 44 | 4 | reserved | 必须为 `0` |
| 48 | N | payload | 按消息类型解析 |

控制帧总长度：

```text
48 + payload_length，最大 4144 字节
```

解析规则：

- 两个方向各自维护序号，接收端要求严格连续，不能重复、跳号。
- 连接确定版本后，后续控制帧必须保持相同版本。
- 协商和认证请求使用全零 SID；服务端分配 SID 后，后续会话消息必须携带该 SID。
- `AUTHENTICATED` 已携带非零 SID。
- `ERROR` 可以发生在分配 SID 之前。
- TCP/TLCP 是字节流，必须按公共头长度字段处理拆包和粘包，不能把一次读取当作一个完整帧。

实现依据：[控制帧编码与校验](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/protocol/codec.cpp)。

### 3. 控制消息编号

`C` 表示客户端，`S` 表示服务端。

| 编号 | 消息 | 方向/用途 | Payload 长度 |
|---:|---|---|---:|
| 1 | NEGOTIATE | 历史基础版本协商，当前服务入口拒绝 | 4 |
| 2 | NEGOTIATED | 历史基础协商响应 | 2 |
| 3 | AUTHENTICATE | C→S，本地用户/设备认证 | 变长 |
| 4 | AUTHENTICATED | S→C，认证及资源准备成功 | 0 |
| 5 | CONFIG | 历史固定网络配置 | 16 |
| 6 | READY | 历史客户端就绪确认 | 0 |
| 7 | ACTIVE | 历史激活通知 | 0 |
| 8 | PING | 心跳挑战 | 8 |
| 9 | PONG | 原样回应心跳挑战 | 8 |
| 10 | CLOSE | 关闭会话 | 2 |
| 11 | ERROR | 协议/认证错误 | 0 或 4 |
| 12 | REAUTHENTICATE | C→S，请求重认证，触发关闭重建 | 0 |
| 13 | POLICY | 历史单目标 TCP 策略 | 8 |
| 14 | DATA_OFFER | 已废弃，当前解码不接受 | — |
| 15、16 | — | 已退役，禁止复用 | — |
| 17 | PLAN_NEGOTIATE | C→S，本地资源能力协商 | 8 |
| 18 | PLAN_SELECTED | S→C，本地模式协商结果 | 8 |
| 19 | PLAN_SNAPSHOT | S→C，完整连接配置快照 | 32～3632 |
| 20 | PLAN_APPLIED | C→S，配置安装结果 | 12 |
| 21 | PLAN_ACTIVE | S→C，会话正式激活 | 8 |
| 22 | RESOURCE_NEGOTIATE | C→S，控制中心模式协商 | 8 |
| 23 | RESOURCE_SELECTED | S→C，控制中心模式协商结果 | 8 |
| 24 | TOKEN_AUTHENTICATE | C→S，控制中心认证信息 | 当前最大 2376 |
| 25 | UDP_EXPORT_OFFER | S→C，UDP 初始参数 | 64 |
| 26 | KEY_UPDATE | S→C，下一 epoch 参数 | 64 |
| 27 | KEY_READY | C→S，新密钥准备完成 | 8 |
| 28 | KEY_COMMIT | S→C，提交换钥 | 8 |
| 29 | KEY_DONE | C→S，换钥完成 | 8 |
| 30 | KEY_REQUEST | C→S，请求提前换钥 | 8 |
| 31 | STREAM_OFFER | S→C，独立 TLCP 数据通道参数 | 48 |

当前正常连接使用 `17～21` 或 `22～24 + 19～21`，并根据数据通道选择接收 `25` 或 `31`。

### 4. 能力与数据通道协商

消息 `17、18、22、23` 共用 8 字节结构：

| Payload 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| 0 | 2 | profile | 本地模式 `1`；控制中心模式 `2` |
| 2 | 2 | schema | 固定 `1` |
| 4 | 2 | capabilities | 能力位图 |
| 6 | 2 | transport/reserved | HVPN/4 选择通道；HVPN/3 必须为零 |

能力位：

| 位值 | 含义 |
|---:|---|
| `0x0001` | TCP 策略能力 |
| `0x0002` | UDP 策略能力 |
| `0x0004` | ICMP 策略能力 |
| `0x0008` | DNS 配置能力 |
| `0x0010` | Full Tunnel 安装能力 |
| `0x0020` | UDP Exporter v2 |
| `0x0040` | UDP 在线换钥 |
| `0x0080` | 认证错误详情 |

约束：

- TCP、UDP、ICMP 三个位必须具备。
- 使用 UDP 数据面时，必须同时具备 `0x0020` 和 `0x0040`。
- 未知能力位拒绝。
- DNS、Full Tunnel 是否必需，取决于实际下发配置。
- HVPN/4 的最后一个 BE16：`0` 默认 TLCP，`1` 显式 TLCP，`2` 显式 UDP。
- 服务端确认 HVPN/4 通道时写入明确的 `1` 或 `2`，不会静默切换通道。

例如，本地模式、基础能力加 Exporter/换钥、选择 UDP：

```text
00 01  00 01  00 67  00 02
profile schema caps   transport
```

注意：TCP/UDP 能力位描述的是内层业务及策略能力，实际外层数据通道由最后的 transport 字段选择。

### 5. 认证报文

**5.1 本地认证：AUTHENTICATE，消息 3**

| Payload 偏移 | 长度 | 字段 |
|---:|---:|---|
| 0 | 1 | 格式版本，固定 `1` |
| 1 | 1 | user_length，`1～64` |
| 2 | 1 | device_length，`1～64` |
| 3 | 1 | reserved，固定 `0` |
| 4 | U | 用户名 |
| 4+U | D | 设备名 |

总长：

```text
4 + U + D，实际最大 132 字节
```

用户名和设备名只允许字母、数字、`-`、`_`。认证还会匹配 TLCP 对端签名证书的 SM3 指纹；报文中不传指纹或密码。

**5.2 控制中心认证：TOKEN_AUTHENTICATE，消息 24**

当前连接处理代码**只接受 `method=3`**：

| Payload 偏移 | 长度 | 字段 |
|---:|---:|---|
| 0 | 2 | method，固定 `3` |
| 2 | 2 | token_length，`1～2048` |
| 4 | 2 | origin_length，`9～256` |
| 6 | 2 | device_length，`1～64` |
| 8 | T | token |
| 8+T | O | 控制中心 HTTPS origin |
| 8+T+O | D | deviceId |

总长：

```text
8 + T + O + D，最大 2376 字节
```

字段要求：

- token 不带 `Bearer ` 前缀，允许字符为字母、数字及 `- . _ ~ + / =`。
- origin 使用 `https://主机[:端口]`，不传接口路径。
- deviceId 允许字母、数字、`-`、`_`、`.`。
- 服务端另外从已验证 TLCP 证书取得身份信息，再请求控制中心。

底层编解码器还保留 `method=1/2` 格式识别，但当前服务连接流程会拒绝它们，不能将“解码成功”理解为“可接入”。

实现依据：[本地认证](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/authentication/local.cpp)、[连接认证流程](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/worker/connection.cpp)。

### 6. 配置快照：PLAN_SNAPSHOT，消息 19

Payload 由固定头、路由数组、DNS 数组、规则数组组成：

```text
固定头 32 字节
+ Route[route_count]，每项 8 字节
+ DNS[dns_count]，每项 4 字节
+ Rule[rule_count]，每项 12 字节
```

固定头：

| Payload 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| 0 | 2 | schema | `1` |
| 2 | 1 | mode | `0` 分流；`1` 全隧道 |
| 3 | 1 | reserved | `0` |
| 4 | 8 | policy_version | 非零配置版本 |
| 12 | 4 | VIP | 客户端虚拟 IPv4 |
| 16 | 4 | gateway | 虚拟网关 IPv4 |
| 20 | 2 | MTU | `576～1400` |
| 22 | 2 | route_count | 最大 `64` |
| 24 | 2 | dns_count | 最大 `4` |
| 26 | 2 | rule_count | 最大 `256` |
| 28 | 4 | reserved | `0` |

每条 Route：

| 项内偏移 | 长度 | 字段 |
|---:|---:|---|
| 0 | 4 | 网络地址 |
| 4 | 1 | 前缀长度 |
| 5 | 3 | reserved，必须为零 |

每个 DNS 项就是一个 4 字节 IPv4 地址。

每条 Rule：

| 项内偏移 | 长度 | 字段 |
|---:|---:|---|
| 0 | 4 | 目标网络地址 |
| 4 | 1 | 前缀长度 |
| 5 | 1 | IP 协议：`0=Any、1=ICMP、6=TCP、17=UDP` |
| 6 | 1 | action：`0=Allow、1=Deny` |
| 7 | 1 | reserved，必须为零 |
| 8 | 2 | 起始端口 |
| 10 | 2 | 结束端口 |

端口为包含边界的区间；TCP/UDP 的 `0,0` 表示任意端口。Any 和 ICMP 必须使用 `0,0`。

快照精确长度：

```text
32 + 8×route_count + 4×dns_count + 12×rule_count
最大 = 3632 字节
```

策略语义：

- 默认拒绝；匹配 Allow 才能放行。
- 匹配 Deny 优先拒绝，不依赖规则先后顺序。
- 分流模式必须有路由，Allow 目标必须被路由覆盖。
- 全隧道模式要求 route_count 为零。
- DNS 地址必须同时得到 TCP/53 和 UDP/53 授权。
- 网络地址必须与前缀匹配，不能带非零主机位。

**配置确认：**

| 消息 | Payload |
|---|---|
| PLAN_APPLIED，20 | `policy_version:BE64 + status:BE16 + reserved:BE16` |
| PLAN_ACTIVE，21 | `policy_version:BE64` |

`status=0` 表示安装成功，`1` 表示失败。服务端同时校验公共头 SID 和 policy_version；配置确认成功、数据通道验证完成后才发送 PLAN_ACTIVE。

实现依据：[ConnectionPlan 编解码](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/protocol/connection_plan.cpp)。

### 7. 独立 TLCP 数据通道

**7.1 STREAM_OFFER，消息 31**

这是通过**控制通道**下发的 48 字节 Payload：

| Payload 偏移 | 长度 | 字段 |
|---:|---:|---|
| 0 | 4 | 数据服务 IPv4 |
| 4 | 2 | 数据服务 TCP 端口 |
| 6 | 2 | MTU，`576～1400` |
| 8 | 4 | bind_timeout_ms，固定 `5000` |
| 12 | 4 | reserved，`0` |
| 16 | 32 | 一次性绑定 token，不能全零 |

客户端连接该地址，完成另一轮双向 TLCP 握手后，发送 BIND。token 有效期 5 秒，并绑定控制连接的对端证书指纹；成功消费后失效。

**7.2 HVT4 数据记录头：16 字节**

```text
独立 TLCP 内：
+------------------+--------------------+
| HVT4 Header：16  | Payload            |
+------------------+--------------------+
```

| 偏移 | 长度 | 字段 |
|---:|---:|---|
| 0 | 4 | magic，ASCII `HVT4`，即 `0x48565434` |
| 4 | 1 | kind |
| 5 | 1 | reserved，`0` |
| 6 | 2 | payload_length |
| 8 | 8 | sequence，从 `1` 开始 |

| kind | 名称 | Payload |
|---:|---|---|
| 1 | BIND，C→S | `SID[16] + token[32]`，共 48 字节 |
| 2 | BOUND，S→C | 空 |
| 3 | PACKET，双向 | 一个完整 IPv4 包，20～1400 字节 |

两个方向独立连续编号，BIND/BOUND 也占用序号。PACKET 不再重复携带 SID，所属会话由绑定后的连接确定。

单条记录最大 `16+1400=1416` 字节，**不含 TLCP 自身开销**。

实现依据：[HVT4 编解码](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/protocol/data_channel.cpp)、[票据与流通道](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/dataplane/stream/channel.cpp)。

### 8. UDP 参数与密钥派生

**8.1 UDP_EXPORT_OFFER，消息 25**

通过控制 TLCP 下发，Payload 固定 64 字节：

| Payload 偏移 | 长度 | 字段 | 取值 |
|---:|---:|---|---|
| 0 | 2 | key_profile | `2` |
| 2 | 2 | UDP wire version | `3` |
| 4 | 4 | epoch | 初始必须为 `1` |
| 8 | 4 | UDP 服务 IPv4 | 服务端地址 |
| 12 | 2 | UDP 服务端口 | 非零 |
| 14 | 2 | MTU | `576～1400` |
| 16 | 4 | lifetime_seconds | 默认 `600`，范围 `31～86400` |
| 20 | 4 | packet_limit | 默认 `1048576`，范围 `4096～1048576` |
| 24 | 2 | replay_window | 固定 `256` |
| 26 | 2 | binding_timeout_ms | 固定 `5000` |
| 28 | 4 | reserved | `0` |
| 32 | 32 | public_random | 公开随机数 |

这里的随机数是密钥域分离输入，**不是秘密 seed，也不是直接传输的数据密钥**。

**8.2 Exporter 输入与输出**

使用控制 TLCP 连接调用 `SSL_export_keying_material`：

```text
label = "EXPERIMENTAL-HVPN-UDP-SM4-GCM-v2"

context =
    BE16(3)
  || BE16(control_profile)
  || SID[16]
  || offer[64]

context 长度 = 84 字节
输出材料长度 = 40 字节
use_context = 1
```

即使控制帧使用 HVPN/4，这里的首个 BE16 仍为 `3`。

40 字节材料：

| 偏移 | 长度 | 用途 |
|---:|---:|---|
| 0 | 16 | C→S 的 SM4 密钥 |
| 16 | 16 | S→C 的 SM4 密钥 |
| 32 | 4 | C→S 的 nonce prefix |
| 36 | 4 | S→C 的 nonce prefix |

这些材料由双方独立派生，不作为报文 Payload 发送。

实现依据：[UDP Exporter 格式](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/protocol/udp_export.cpp)。

### 9. UDP 数据报：48 字节头 + 密文 + 16 字节 Tag

```text
+-------------------+-----------------------+-------------+
| HVD3 Header：48   | Ciphertext：N 字节    | GCM Tag：16 |
+-------------------+-----------------------+-------------+
```

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| 0 | 4 | magic | `0x48564433`，ASCII `HVD3` |
| 4 | 2 | version | 固定 `3` |
| 6 | 2 | header_length | 固定 `48` |
| 8 | 2 | type | UDP 消息类型 |
| 10 | 2 | reserved | `0` |
| 12 | 16 | SID | 非零会话 ID |
| 28 | 4 | epoch | 非零，且不能为 `0xFFFFFFFF` |
| 32 | 8 | sequence | 本方向、本 epoch 的序号 |
| 40 | 2 | plaintext_length | 与密文长度相同 |
| 42 | 2 | cipher_suite | 固定 `1` |
| 44 | 4 | reserved | `0` |
| 48 | N | ciphertext | SM4-GCM 密文 |
| 48+N | 16 | tag | GCM 认证标签 |

UDP 类型：

| type | 名称 | 加密前 Payload | UDP Payload 总长 |
|---:|---|---|---:|
| 1 | DATA | 完整 IPv4 包，20～1400 字节 | 84～1464 |
| 2 | HELLO | 16 字节 | 80 |
| 3 | CHALLENGE | 16 字节服务端挑战 | 80 |
| 4 | RESPONSE | 原样返回挑战，16 字节 | 80 |
| 5 | KEEPALIVE | 空 | 64 |

密码处理：

```text
算法 = SM4-GCM
Key  = 16 字节方向密钥
IV   = nonce_prefix[4] || BE64(sequence)
AAD  = 完整 48 字节 HVD3 头
Tag  = 16 字节
```

头部明文可见，但受 GCM 认证保护。KEEPALIVE 虽然没有密文内容，仍包含头部和认证标签。

序号与重放控制：

- 两个方向分别编号，每个新 epoch 使用对应的新密钥和序号状态。
- 不要求序号严格连续，允许窗口内乱序。
- 使用 256 位重放窗口，拒绝重复及过旧报文。
- 序号不能为零，且不能超过服务端配置的 packet_limit。
- 接收端校验 SID、epoch、Tag；通过验证后才提交重放状态。

1464 字节上限是 **UDP Payload** 长度，不包含外层 IP/UDP 头。

实现依据：[UDP 报文编解码](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/protocol/udp.cpp)、[SM4-GCM 实现](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/crypto/udp_cipher.cpp)。

### 10. UDP 端点绑定与在线换钥

端点绑定在客户端配置确认后进行：

```text
客户端                               服务端
   |--- HELLO，加密的16字节内容 ------>|
   |<-- CHALLENGE，加密的16字节随机数 --|
   |--- RESPONSE，原样回送挑战 ------->|
   |<-- 控制通道 PLAN_ACTIVE ----------|
```

服务端验证挑战响应，并将会话绑定到客户端的 UDP 源端点。不是收到一个带正确 SID 的 UDP 包就激活。

在线换钥全部通过**控制 TLCP**传输：

```text
服务端                         客户端
   |--- KEY_UPDATE，26 ---------->|
   |<-- KEY_READY，27 ------------|
   |--- KEY_COMMIT，28 ---------->|
   |<-- KEY_DONE，29 -------------|
```

- KEY_UPDATE 复用 64 字节 UDP offer 格式，新 epoch 大于 1。
- 新 public_random 和 epoch 进入 Exporter context，重新派生材料。
- epoch 不能为 `0xFFFFFFFF`。
- KEY_READY、KEY_COMMIT、KEY_DONE 共用：

```text
epoch:BE32 + reserved:BE32(0)
```

- 客户端可发 KEY_REQUEST，结构相同，epoch 指当前 epoch，请求服务端提前换钥。
- 请求不能修改密钥寿命、包数预算或会话期限。
- 独立 TLCP 数据模式不使用这套 UDP 换钥消息。

实现依据：[UDP 数据通道与换钥](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/dataplane/udp_data_path.cpp)。

### 11. 内层 IPv4 报文约束

两种数据面承载的都是完整 IPv4 包，从 IPv4 头开始，**不包含以太网头**。

当前通用校验要求：

- 首字节必须为 `0x45`：IPv4、20 字节头，无 IP Options。
- IPv4 Total Length 必须精确等于实际报文长度。
- IPv4 头校验和正确。
- 不支持 IPv6。
- 不允许分片；分片偏移、MF 和保留标志必须为零，DF 可以设置。
- 通用长度范围为 20～1400；实际会话还受配置 MTU 和授权策略约束。

通用 IPv4 格式校验通过后，还需执行会话地址和 TCP/UDP/ICMP 策略检查。

### 12. 心跳、关闭与错误

**PING/PONG**

Payload 固定 8 字节。服务端发送随机挑战，客户端 PONG 必须原样返回。当前服务逻辑约每 20 秒发起心跳，等待 PONG 超过 10 秒关闭。

**CLOSE**

Payload 为一个 BE16：

| 值 | 含义 |
|---:|---|
| 1 | normal，正常关闭 |
| 2 | protocol，协议错误 |
| 3 | authentication，认证问题 |
| 4 | timeout，超时 |
| 5 | admin，管理关闭 |
| 6 | transport，传输问题 |
| 7 | reauthenticate，需要重新认证 |
| 8 | resource，资源问题 |

重认证当前通过关闭并重建连接完成，不是在原会话内重新交换认证材料。

**ERROR**

错误码位于公共头 `error_code`，取值为 `1～25`：

```text
 1 invalid_argument       2 truncated           3 oversized
 4 bad_magic              5 bad_version         6 unknown_type
 7 bad_header             8 bad_payload         9 invalid_session
10 invalid_sequence      11 duplicate          12 too_old
13 sequence_exhausted    14 invalid_state      15 timeout
16 authentication        17 resource_exhausted 18 would_read
19 would_write           20 interrupted        21 closed
22 system                23 crypto             24 unsupported
25 internal
```

这是编码允许的错误码集合，不代表运行时会向对端发送每一种内部错误。

普通 ERROR 的 Payload 为空。协商错误详情能力后，认证错误 `error_code=16` 可以附带 4 字节：

```text
schema:BE16(1) + reason:BE16
```

| reason | 含义 |
|---:|---|
| 1 | device_denied |
| 2 | gateway_denied |
| 3 | request_invalid |
| 4 | service_unavailable |
| 5 | response_invalid |

实现依据：[错误枚举](C:/Users/2004l/source/repos/caelispect/gateway/production-server/include/hvpn/common/result.hpp)、[控制状态机](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/control/machine.cpp)。

### 13. 一次完整连接的报文顺序

以当前控制中心模式、HVPN/4 为例：

```text
1. 建立控制 TCP，完成双向 TLCP

C → S  RESOURCE_NEGOTIATE  22   SID=0，C序号1
S → C  RESOURCE_SELECTED   23   SID=0，S序号1

C → S  TOKEN_AUTHENTICATE  24   SID=0，C序号2，method=3

       服务端请求控制中心、校验资源与策略、
       准备SID/VIP及数据通道资源

S → C  AUTHENTICATED        4   新SID，S序号2
S → C  PLAN_SNAPSHOT       19   新SID，S序号3
S → C  STREAM_OFFER        31   新SID，S序号4
       或 UDP_EXPORT_OFFER 25

C → S  PLAN_APPLIED        20   新SID，C序号3

2. 完成所选数据通道验证
   TLCP：独立握手 → BIND → BOUND
   UDP ：HELLO → CHALLENGE → RESPONSE

S → C  PLAN_ACTIVE         21   新SID，S序号5

3. 双向业务流量；控制连接继续承担心跳、关闭和UDP换钥
```

独立 TLCP 的绑定和 PLAN_APPLIED 可以在不同先后顺序完成，但必须两者都成功才激活。上面的控制序号示例假设期间没有插入其他控制消息。

本次总结依据当前源码静态核对，未修改文件或进行抓包验证。

