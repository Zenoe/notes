# PLAN_SNAPSHOT vpn配置消息
`RESOURCE_SELECTED`（type 23）只确认协议 profile、schema 和客户端能力；**VIP、网关、路由、DNS 和访问策略由 `PLAN_SNAPSHOT`（type 19）下发**。

完整顺序是：

```text
客户端 → 服务端  RESOURCE_NEGOTIATE  (22)：提出 profile 和能力
客户端 ← 服务端  RESOURCE_SELECTED   (23)：确认 profile 和能力
客户端 → 服务端  TOKEN_AUTHENTICATE (24)：发送控制中心 token

                 服务端向控制中心获取并转换配置

客户端 ← 服务端  AUTHENTICATED      (4)：消息头携带新 session_id
客户端 ← 服务端  PLAN_SNAPSHOT      (19)：VIP、网关、路由、DNS、策略等
客户端 ← 服务端  DATA_OFFER         (14)：独立 UDP 端点及密钥协商材料
客户端 → 服务端  PLAN_APPLIED       (20)：确认配置安装结果和策略版本
                 完成 UDP 路径绑定
客户端 ← 服务端  PLAN_ACTIVE        (21)：确认会话激活
```

`PLAN_SNAPSHOT` 是通过 TLCP 发送的**二进制消息**，不是控制中心的原始 JSON。消息由 48 字节公共头和 payload 组成，公共头中包含 `type=19`、`payload_length`、`session_id` 和控制 sequence。

payload 中所有多字节整数均为**网络大端序**：

| payload 偏移 | 长度 | 内容 |
|---:|---:|---|
| 0 | 2 | `schemaVersion`，当前为 1 |
| 2 | 1 | 模式：0 = Split，1 = Full |
| 3 | 1 | 保留，必须为 0 |
| 4 | 8 | `policyVersion`，非零 |
| 12 | 4 | 客户端虚拟 IP，IPv4 |
| 16 | 4 | 网关虚拟 IP，IPv4 |
| 20 | 2 | MTU，当前为 1200 |
| 22 | 2 | 路由数量 `R`，最多 64 |
| 24 | 2 | DNS 数量 `D`，最多 4 |
| 26 | 2 | 策略规则数量 `P`，最多 256 |
| 28 | 4 | 保留，必须为 0 |
| 32 起 | `8 × R` | 路由数组 |
| 随后 | `4 × D` | DNS IPv4 数组 |
| 随后 | `12 × P` | 策略规则数组 |

例如控制中心返回 `10.8.0.2/32`，则快照 payload 的偏移 12 处是 `0a 08 00 02`，偏移 16 处的网关是 `0a 08 00 01`，即 `10.8.0.1`。

数组元素格式是：

- **路由，8 字节**：IPv4 网络地址 4 字节、前缀长度 1 字节、保留 3 字节。
- **DNS，4 字节**：一个 IPv4 地址。
- **策略，12 字节**：网络地址 4 字节、前缀长度 1 字节、协议 1 字节、Allow/Deny 1 字节、保留 1 字节、起始端口和结束端口各 2 字节。Deny 优先，无匹配拒绝。

**UDP 数据端点不在 `PLAN_SNAPSHOT` 中**，客户端要从紧随其后的 `DATA_OFFER` 获取。客户端安装快照后，用同一 `session_id` 和快照中的 `policyVersion` 发送 `PLAN_APPLIED`；完成 UDP 绑定并收到对应 `PLAN_ACTIVE` 后才能放行业务。

完整字段、边界检查和测试向量见：[客户端控制中心资源契约](C:/Users/2004l/source/repos/caelispect/gateway/production-server/docs/client-control-center-resources-contract.md) 和 [快照二进制布局](C:/Users/2004l/source/repos/caelispect/gateway/production-server/docs/client-stage4-connection-contract.md:27)。

