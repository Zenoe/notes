## 0024规范
**UDP 数据通道不是必须的，可以删除。** 按刚才核对的 GM/T 0024—2023 条款，没有要求产品必须提供独立 UDP 数据通道。保留 TLCP 控制通道和独立 TLCP 数据通道，可以继续实现 VPN。

规范来源：:codex-file-citation{path="C:/Users/2004l/source/repos/caelispect/docs/GMT0024-2023 SSLVPN技术规范.pdf" purpose="source"}

结合你当前以规范符合性和可靠部署为目标，建议统一为：

```text
客户端 ── TLCP 控制连接 ── 握手、认证、配置、心跳、会话管理
客户端 ── TLCP 数据连接 ── 会话绑定、IP 报文传输 ── TUN
```

这能减少自定义密码协议、密钥派生、重放窗口、UDP 路径绑定和在线换钥的维护成本。但**删除 UDP 不等于自动符合规范**，TLCP 工作密钥更新、密码部件、随机源、管理员认证等差距仍需处理。

需要接受的取舍是：外层 TCP 丢包会阻塞后续数据，弱网下可能影响内层 TCP，以及实时语音、视频等业务。**内层 UDP 流量仍然可以通过 TLCP 隧道传输**，只是底层承载改为可靠流。

如果决定删除，应同步清理服务端和客户端的传输协商、UDP 配置、密码及重放模块、指标、测试和契约；协议中原有 UDP 类型编号保留为废弃值，避免后续复用引发兼容问题。

## server

**UDP 专属实现已经集中，但目前还不能只删除文件就完成移除。** 还需要清理装配入口、构建依赖和协议处理分支。

以下路径均相对于 `gateway/production-server/`。

可以整文件删除的 UDP 实现：

```text
include/hvpn/dataplane/udp_data_path.hpp
src/dataplane/udp_data_path.cpp
include/hvpn/dataplane/udp_transport.hpp
src/dataplane/udp_transport.cpp

include/hvpn/dataplane/session.hpp
src/dataplane/session.cpp
include/hvpn/dataplane/socket.hpp
src/dataplane/socket.cpp

include/hvpn/crypto/udp_cipher.hpp
src/crypto/udp_cipher.cpp
include/hvpn/crypto/epochs.hpp
src/crypto/epochs.cpp

include/hvpn/control/rekey.hpp
```

其中 `dataplane/session` 是 **UDP 数据会话**，不是公共控制会话；不要误删 `session/` 下的租约和路由目录模块。

同时需要修改这些公共文件：

| 文件 | 需要清理的内容 |
|---|---|
| `worker/connection.hpp/.cpp` | `udp_path`、UDP grant、Exporter 回调、KEY_READY/DONE/REQUEST 分支；`data_path()` 只返回 TLCP 路径 |
| `worker/runtime.cpp` | `udp_transport_`、`from_udp()`、`flush_udp()`、UDP 发送分支、socket 初始化、epoll token 5、相关定时处理 |
| `CMakeLists.txt` | 删除 `hvpn_dataplane` 目标及链接；从 `hvpn_crypto` 删除 UDP cipher、epochs 源文件 |
| 配置解析和示例配置 | 清理 UDP 监听/公告端点及 UDP 专属换钥配置，保留公共会话期限与重认证配置 |
| 协商和控制状态机 | 明确拒绝 UDP 选择及 UDP 专属消息，停止公告 UDP 能力 |
| 测试工程 | 删除 UDP 专属测试；混合测试和参考客户端保留 TLCP 部分 |

**协议文件需要先清理引用，再删除：**

```text
include/hvpn/protocol/udp.hpp
src/protocol/udp.cpp
include/hvpn/protocol/udp_export.hpp
src/protocol/udp_export.cpp
```

当前公共控制代码仍使用 `protocol::udp::u16/put16` 等整数工具别名。先改成 `network_integer::*`，再删除 UDP 协议实现。历史消息编号应保留为已停用编号，不能分配给其他用途。

以下公共代码必须保留：

- `crypto/random.*`：session_id、心跳随机挑战仍然使用。
- `common/network_integer.hpp`、`common/session_policy.hpp` 中的公共部分。
- `dataplane/data_path.hpp`、`tcp_*`、`stream/`。
- `tlcp/`：控制通道和 TLCP 数据通道都需要。
- PacketPool、TUN、授权策略、认证、租约、路由目录。

这次没有修改文件。更完整的边界说明见[数据通道拆分说明](C:/Users/2004l/source/repos/caelispect/gateway/production-server/docs/data-channel-boundaries.md)。


## client
可以删除 **UDP 数据通道实现的 5 个文件**，但要同时移除工厂和构建注册；直接删文件会导致默认配置编译失败。

- [dataPlane.h](C:/Users/2004l/source/repos/caelispect/client/tlcp/dataPlane.h) 和 [dataPlane.cpp](C:/Users/2004l/source/repos/caelispect/client/tlcp/dataPlane.cpp)：UDP 数据面。
- [udpCrypto.cpp](C:/Users/2004l/source/repos/caelispect/client/tlcp/udpCrypto.cpp)：UDP 加密实现。
- [udpChannelControl.h](C:/Users/2004l/source/repos/caelispect/client/tlcp/udpChannelControl.h) 和 [udpChannelControl.cpp](C:/Users/2004l/source/repos/caelispect/client/tlcp/udpChannelControl.cpp)：UDP OFFER、Exporter 和换钥控制。

配套需要调整：

1. 在 [dataChannelFactory.cpp](C:/Users/2004l/source/repos/caelispect/client/tlcp/dataChannelFactory.cpp) 删除 `dataPlane.h` 的引用和 `DataTransport::Udp` 创建分支。
2. 在 [CMakeLists.txt](C:/Users/2004l/source/repos/caelispect/client/tlcp/CMakeLists.txt) 删除这些源文件及 UDP 构建条件，并调整 [桌面 helper 构建配置](C:/Users/2004l/source/repos/caelispect/cmake/gm_tunnel_build.cmake)。
3. 删除或改造 UDP 专项测试和双通道测试；部分通用控制测试目前也使用 `UdpChannelControl` 作为测试替身，需要迁移到 TLCP 或通用 mock。
4. 决定是否保留界面、命令行中的 UDP 选项及协议协商枚举。若保留，应继续明确返回“不支持”。

**暂时不能直接删除 `udp.h`、`udp.cpp` 和 `udpExporter.h`**：当前帧校验、TLCP transport、认证辅助模块及测试仍引用其中的协议校验或工具代码；认证库和服务也仍编译 `udp.cpp`。若要连这些文件一起清除，需要先迁移共用工具、移除或替换 UDP 协议校验与 Exporter 引用，并更新构建依赖。

[ControlMachine](C:/Users/2004l/source/repos/caelispect/client/tlcp/control.cpp) 还保留 HVPN/3 必须选择 UDP 的兼容判断。删除 UDP 后，**HVPN/3 数据连接将不可用**；如果产品也要去掉 HVPN/3，应同步清理版本协商及相关测试。保留 TLCP 数据通道则使用 HVPN/4。

如果只是停止交付 UDP，实现上更直接的是先设置：

```text
-DCAELISPECT_CHANNEL_UDP=OFF
```

此前的仅 TLCP Debug 构建和测试已通过；这能先排除上述 UDP 实现，之后再按清单物理删除。详细边界见[数据通道结构说明](C:/Users/2004l/source/repos/caelispect/docs/gm-vpn/data-channel-architecture.md)。

