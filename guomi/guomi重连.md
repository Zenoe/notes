## metric 波动触发重连 是从哪里看出来
从服务日志中的这组记录判断出来的：

```text
[08:28:45.144Z] network removed= "i:19985273102270464:1:1:45:192.168.1.47"
[08:28:45.144Z] network added=   "i:19985273102270464:1:1:50:192.168.1.47"
[08:28:45.144Z] reconnect reason= network-change
```

`i:` 记录的字段依次是：

```text
接口ID : 是否启用 : 是否物理网卡 : metric : IP地址
```

这两行只有 **metric 从 45 变为 50**，接口 ID、启用状态和 IP 都没变。同时，紧邻的 `egress control`、`egress data` 日志中，出口的 old/new 完全相同。

随后还有反向变化：

```text
[08:29:37.486Z] network removed= "...:50:192.168.1.47"
[08:29:37.486Z] network added=   "...:45:192.168.1.47"
[08:29:37.487Z] reconnect reason= network-change
```

代码原先把 metric 纳入网络快照，任何字段不同都会返回 `networkChanged=true`，后端随后主动重建。因此能确定这些重连由 metric 变化触发；**日志尚不能说明 Windows 为什么调整 metric**。

原始日志位置：[Caelispect-service.log](C:/ProgramData/Caelispect/log/Caelispect-service.log)。日志时间是 UTC，上述第一组对应本地时间 **16:28:45**。

## 触发重连的代码是在哪里，单独的接口 metric 波动不再触发重连是如何修改的
触发链路分三处：

1. [RoutedInterface::networkChanged()](C:/Users/2004l/source/repos/caelispect/platformnetwork/routedInterface.cpp:114) 比较当前网络快照和连接时的基线，不同就返回 `true`。
2. [RealConfiguration::networkChanged()](C:/Users/2004l/source/repos/caelispect/client/tlcp/realConfiguration.cpp:56) 每秒检查一次，把上述结果与控制/UDP 出口、网卡地址变化汇总。
3. [TlcpVpnBackend::tick()](C:/Users/2004l/source/repos/caelispect/client/tlcp/tlcpVpnBackend.cpp:150) 收到变化后执行：

```cpp
reconnectRequested_ = true;
machine_.close(7);
transition(ControlState::Draining);
```

随后清理旧会话，再建立新会话。

具体修正在 [RoutedInterface::fingerprint()](C:/Users/2004l/source/repos/caelispect/platformnetwork/routedInterface.cpp:89)：从**网卡快照**中去掉 `iface.metric`。

```cpp
// 修改前
QString("i:%1:%2:%3:%4:%5")
    .arg(iface.id.value)
    .arg(iface.up)
    .arg(iface.physical)
    .arg(iface.metric)
    .arg(addresses.join(','));

// 修改后
QString("i:%1:%2:%3:%4")
    .arg(iface.id.value)
    .arg(iface.up)
    .arg(iface.physical)
    .arg(addresses.join(','));
```

因此，只有接口 metric 从 `45 → 50`、其他字段不变时，快照保持一致，不再触发重连。

**路由条目的 `r.metric` 仍参与比较**；实际控制/UDP 出口检查也保留。此次改动仅忽略接口自身 metric 的单独波动。


## transition(ControlState::Draining); 这句执行重连吗
**这句本身不执行重连**，它把状态切换到 `Draining`，表示正在关闭、清理旧连接。

这三句配合起来才发起重建：

```cpp
reconnectRequested_ = true;          // 标记清理后需要重连
machine_.close(7);                   // 发起旧会话关闭与清理
transition(ControlState::Draining);  // 进入关闭阶段
```

后续 `tick()` 在关闭完成或等待达到 2 秒时调用 `finish()`。`finish()` 检查重连标记，清理完成且没有回滚错误时安排重试；到达重试时间后调用 `Start()` 建立新会话。

所以流程是：**标记重连 → 关闭旧会话 → 确认清理 → 等待退避 → 启动新会话**。


## 最终由 `tick()` 中的 **`Start()`** 执行新连接建立：

```cpp
if (!transport_) {
    if (retryAt_ && now >= retryAt_)
        Start();  // 最终执行重连
    return;
}
```

位置：[tlcpVpnBackend.cpp](C:/Users/2004l/source/repos/caelispect/client/tlcp/tlcpVpnBackend.cpp)

调用链是：

```text
tick() 检测网络变化
  → 标记 reconnectRequested_
  → 进入 Draining
  → finish() 清理旧连接并设置 retryAt_
  → 后续 tick() 到达 retryAt_
  → Start() 创建新 transport，重新连接、握手和认证
```
