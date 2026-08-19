当前工程存在 4 类日志脱敏机制。完整结果如下。

## 脱敏控制
`<redacted; chars=...>` 由认证模块统一日志脱敏控制：

[authenticationController.cpp](C:/Users/2004l/source/repos/caelispect/client/authentication/src/authenticationController.cpp:122)

字段规则在 `isSensitiveField()`：

```cpp
QStringLiteral("authcode"),
QStringLiteral("state"),
QStringLiteral("deviceid"),
```

因此：

- `authCode`
- `deviceId`
- `state`

都会被识别为敏感字段。

具体替换格式由 `redactedValueSummary()` 控制：

```cpp
return QStringLiteral("<redacted; chars=%1>").arg(text.size());
```

日志正文通过：

```cpp
bodyForLog()
    -> redactedBody()
    -> redactJsonObject()
    -> redactedValueSummary()
```

最终生成：

```json
{
  "authCode": "<redacted; chars=32>",
  "deviceId": "<redacted; chars=64>",
  "state": "<redacted; chars=36>"
}
```

总开关在文件顶部：

```cpp
constexpr bool redactAuthenticationLogs = true;
```



## 1. 认证模块字段脱敏

位置：[authenticationController.cpp](C:/Users/2004l/source/repos/caelispect/client/authentication/src/authenticationController.cpp:60)

明确脱敏字段，不区分大小写：

| 字段 |
|---|
| `password` |
| `encryptedPassword` |
| `username` |
| `code` |
| `uuid` |
| `img` |
| `token` |
| `access_token` |
| `refresh_token` |
| `spaTicket` |
| `ticket` |
| `authorization` |
| `credentialId` |
| `authProof` |
| `challenge_id` |
| `challenge_url` |
| `deviceId` |
| `recipient` |
| `phone` |
| `email` |
| `nonce` |

此外，只要字段名包含以下字符串，也会脱敏：

- `password`
- `token`
- `ticket`
- `authorization`

因此这些字段也会自动脱敏，例如：

- `oldPassword`
- `newPassword`
- `confirmPassword`
- `activation_token`
- `id_token`
- `token_type`
- `AuthorizationToken`
- `spa_ticket`

处理范围：

- 请求 JSON
- 响应 JSON
- 嵌套 JSON 对象
- JSON 数组中的对象
- HTTP Header

显示方式：

- 普通字符串：`<redacted; chars=N>`
- `encryptedPassword`：`<redacted; base64-chars=N; decoded-bytes=N>`
- 非字符串敏感值：`<redacted>`
- 敏感 Header：`<redacted; N bytes>`
- 非 JSON Body：只显示长度和解析错误，不显示原文

认证日志脱敏当前固定启用：

```cpp
constexpr bool redactAuthenticationLogs = true;
```

## 2. SPA 模块脱敏

位置：[gmSpaCodec.cpp](C:/Users/2004l/source/repos/caelispect/client/spa/src/gmSpaCodec.cpp:481)

SPA JSON 明确脱敏字段：

| 字段 |
|---|
| `spaTicket` |
| `authProof` |
| `credentialId` |
| `installationId` |
| `deviceId` |
| `nonce` |

这些字段统一显示为：

```text
<redacted>
```

SPA 还有以下整体脱敏：

- SPA Ticket：仅打印字节数  
  `ticket=<redacted:N-bytes>`
- UDP 请求原始报文：`rawUdpDatagram=<redacted>`
- UDP 响应原始报文：`rawUdpDatagram=<redacted>`

相关位置：

- [spaClient.cpp](C:/Users/2004l/source/repos/caelispect/client/spa/src/spaClient.cpp:36)
- [spaClient.cpp](C:/Users/2004l/source/repos/caelispect/client/spa/src/spaClient.cpp:240)
- [spaClient.cpp](C:/Users/2004l/source/repos/caelispect/client/spa/src/spaClient.cpp:309)

SPA 脱敏日志仅在定义 `SPA_DEBUG_LOGGING` 时存在。

SPA 中没有脱敏、仍会输出的字段包括：

- `requestId`
- `clientTime`
- `requestedService`
- `platform`
- `appVersion`
- `authMode`
- 登录 Host、端口、Scheme
- `expiresAt`
- 加密 Key ID、签名 Key ID
- 报文长度、密文长度、签名长度

## 3. Portal/主界面模块脱敏

位置：[portalController.cpp](C:/Users/2004l/source/repos/caelispect/client/portal/portalController.cpp:99)

明确脱敏内容：

- HTTP `Authorization` Header
  - 只打印长度：`authorization=<redacted; N bytes>`
- VPN 配置成功后的提示：
  - `secrets=<redacted>`

但当前 VPN 配置响应正文脱敏开关是关闭的：

```cpp
constexpr bool redactVpnConfigLogs = false;
```

这意味着 `/user/vpnConfig` 的完整响应目前会写入日志，可能包含：

- WireGuard 私钥
- Preshared Key
- 服务端公钥
- VPN 地址
- DNS
- Endpoint
- AllowedIPs
- 其他完整 VPN 配置

这是当前最严重的日志敏感信息风险。正式环境应改为：

```cpp
constexpr bool redactVpnConfigLogs = true;
```

另外，Portal 的普通请求和响应 Body 没有按字段递归脱敏，以下接口返回的数据会原样打印：

- 终端环境上报
- 健康检查
- 心跳
- 资源列表
- Logout
- 用户信息
- 登录记录

尤其终端上报的 payload 当前会原样输出，可能包含：

- `deviceId`
- 设备名称
- 操作系统信息
- 网卡/MAC 信息
- IP 信息
- 安全环境检查结果

## 4. 通用 Logger 手动脱敏

位置：[logger.cpp](C:/Users/2004l/source/repos/caelispect/common/logger/logger.cpp:363)

调用形式：

```cpp
logger.sensitive(value)
```

Release 构建统一替换成：

```text
XXXXXXXX
```

但 Debug 构建会返回原始值，不进行脱敏。

目前手动使用该机制的数据包括：

| 数据 | 调用位置 |
|---|---|
| Wi-Fi SSID/网络名 | `networkwatcher.cpp`、Windows/Linux 网络监控 |
| Wi-Fi BSSID/网络 ID | `networkwatcher.cpp`、Windows 网络监控 |
| Ping 目标 IP | Windows/Linux PingSender |
| Ping 源 IP | Linux PingSender |
| 默认网关/服务端 IPv4 | `pinghelper.cpp` |
| 路由目标地址 | `windowscommons.cpp` |
| macOS 路由地址 | `macosroutemonitor.cpp` |
| Linux DNS Domain | `dnsutilslinux.cpp` |

需要注意：这些内容在 Debug 版本里全部会明文输出。

## 当前没有实际脱敏的机制

[ipc.h](C:/Users/2004l/source/repos/caelispect/ipc/ipc.h:45) 中虽然函数名是 `sanitizeArguments()`，但实现只是原样返回：

```cpp
return args;
```

所以 IPC 进程参数没有脱敏或过滤。

## 审计结论

当前实际脱敏字段合集为：

```text
password
encryptedPassword
username
code
uuid
img
token
access_token
refresh_token
spaTicket
ticket
authorization
credentialId
authProof
challenge_id
challenge_url
deviceId
recipient
phone
email
nonce
installationId
```

加上模糊匹配规则：

```text
*password*
*token*
*ticket*
*authorization*
```

