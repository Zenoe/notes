## 当前 VPN 连接链路如下，入口在登录成功信号之后。

```text
authentication::Controller::loginSucceeded
  → portal::Controller::startAfterLogin()
  → acquireAndConnectVpn()
  → requestGatewayVpnConfiguration() / connectWithLocalConfiguration()
  → startVpn()
  → CoreController::connectWireGuardConfig()
  → ConnectionController::openConnection()  
     emit sig: openConnectionRequested(serverId, config)
     slot: &VpnConnection::connectToVpn (QueuedConnection)
  → VpnConnection::connectToVpn()
  → WireguardProtocol::start()
  → LocalSocketController 连接结果
  → VpnConnection::connectionStateChanged
  → portal::Controller::handleConnectionState()
  → QML PagePortalConnecting / PagePortalMain
```

| 阶段/状态      | 主要函数                                                         | 实际动作                                                                                          | Portal 界面状态文字                                                                                            |
| -------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| 登录成功       | `portal::Controller::startAfterLogin()`                          | 清空上次流量、错误、资源，置 `m_busy=true`，异步开始连接                                          | `身份认证成功，正在获取零信任配置…`                                                                            |
| 选择配置源     | `acquireAndConnectVpn()`                                         | 正常走网关；仅 `MZ_DEBUG` 且开关启用时读本地 `defaultconf.conf`                                   | 无新增                                                                                                         |
| 获取网关配置   | `requestGatewayVpnConfiguration()`                               | `POST /api/user/vpnConfig`，校验 token、HTTP、JSON、`code==200`，再转换为 WireGuard 配置文本      | 失败：`建立零信任安全连接失败，请检查网络环境，或稍后重试`                                                     |
| 本地测试配置   | `connectWithLocalConfiguration()`                                | 从 `:/config/defaultconf.conf` 读取；仅 Debug 条件编译                                            | 读取失败：`无法读取内置配置`                                                                                   |
| 启动隧道       | `startVpn()`                                                     | 调用 `CoreController::connectWireGuardConfig()`                                                   | `零信任配置已就绪，正在建立安全隧道…`                                                                          |
| 解析与注册配置 | `CoreController::connectWireGuardConfig()`                       | `WireGuardConfigParser::parse()`；新增或更新门户专用 WireGuard Profile，并设为默认节点            | 启动失败：`启动零信任失败（错误码 X）`                                                                         |
| 准备运行配置   | `ConnectionController::openConnection()` → `prepareConnection()` | 验证 WireGuard 服务可用；补充 DNS、MTU、分流、Kill Switch 等本地设置                              | 无直接文字                                                                                                     |
| 发起连接       | `VpnConnection::connectToVpn()`                                  | 设置 `Connecting`；创建 `WireguardProtocol`；调用 `prepare()`、`start()`                          | `正在建立零信任安全连接…`                                                                                      |
| 激活 WireGuard | `WireguardProtocol::startMzImpl()`                               | 通过 `LocalSocketController::activate()` 向本地隧道服务下发 WireGuard 配置；启动每秒状态/流量轮询 | 无直接文字                                                                                                     |
| 已建立         | `WireguardProtocol` 的 `ControllerImpl::connected` 回调          | 状态设为 `Connected`                                                                              | `零信任安全连接已建立`                                                                                         |
| 主界面初始化   | `portal::Controller::handleConnectionState(Connected)`           | 启动连接时长、健康检查、60 秒心跳；刷新资源列表                                                   | 切换主界面                                                                                                     |
| 网络变化重连   | `VpnConnection::reconnectToVpn()`                                | IPC 通知网络切换/唤醒后：`stop()` 再 `start()`                                                    | `网络发生变化，正在重新连接…`                                                                                  |
| 连接错误       | `handleConnectionState(Error)`                                   | 停止计时、健康检查、心跳                                                                          | 状态：`建立零信任安全连接失败，请检查网络环境，或稍后重试`；错误：`安全隧道连接失败，请检查配置和本地隧道服务` |
| 已断开         | `disconnectFromVpn()` → `handleConnectionState(Disconnected)`    | 停止协议、清理状态、停止定时器；若正在登出则继续清理登录态                                        | `安全隧道连接已断开`                                                                                           |
| 用户重试       | `retryConnection()`                                              | 重新回到 `acquireAndConnectVpn()`，再次获取网关配置并建隧道                                       | `正在重新建立安全隧道…`                                                                                        |

底层状态枚举定义在 [vpnProtocol.h](C:/Users/2004l/source/repos/caelispect/client/core/protocols/vpnProtocol.h:22)：

- `Unknown`
- `Disconnected`
- `Preparing`
- `Connecting`
- `Connected`
- `Disconnecting`
- `Reconnecting`
- `Error`

其中门户当前正常连接路径通常直接进入 `Connecting`；`Preparing` 主要是原有通用连接 UI 的 `CoreSignalHandlers::initPrepareConfigHandler()` 使用，不是门户登录后链路的必经状态。

关键代码位置：

- [portalController.cpp](C:/Users/2004l/source/repos/caelispect/client/portal/portalController.cpp:614)
- [coreController.cpp](C:/Users/2004l/source/repos/caelispect/client/core/controllers/coreController.cpp:182)
- [connectionController.cpp](C:/Users/2004l/source/repos/caelispect/client/core/controllers/connectionController.cpp:54)
- [vpnConnection.cpp](C:/Users/2004l/source/repos/caelispect/client/vpnConnection.cpp:155)
- [wireGuardProtocol.cpp](C:/Users/2004l/source/repos/caelispect/client/core/protocols/wireGuardProtocol.cpp:20)
- [PagePortalConnecting.qml](C:/Users/2004l/source/repos/caelispect/client/ui/qml/Pages2/PagePortalConnecting.qml:28)

## emit connectionStateChanged to notify qml

它是有用的，主要用于通知 QML 属性重新读取。

在 `connectionUiController.h` 中：

```cpp
Q_PROPERTY(bool isConnected
           READ isConnected
           NOTIFY connectionStateChanged)

Q_PROPERTY(bool isConnectionInProgress
           READ isConnectionInProgress
           NOTIFY connectionStateChanged)

Q_PROPERTY(QString connectionStateText
           READ connectionStateText
           NOTIFY connectionStateChanged)
```

因此：

```cpp
emit connectionStateChanged();
```

会通知 QML：

```qml
text: ConnectionController.connectionStateText
enabled: !ConnectionController.isConnectionInProgress
visible: ConnectionController.isConnected
```

QML 收到信号后，会重新调用：

```cpp
isConnected()
isConnectionInProgress()
connectionStateText()
```

所以信号本身没有参数并不代表没作用。它是 Qt `Q_PROPERTY` 的统一变更通知信号。

完整流程：

```text
VpnConnection::connectionStateChanged(state)
        ↓
ConnectionUiController::onConnectionStateChanged(state)
        ↓
修改内部字段：
    m_isConnected
    m_isConnectionInProgress
    m_connectionStateText
        ↓
emit connectionStateChanged()
        ↓
QML 重新读取三个 Q_PROPERTY
```

这里的信号名虽然与 `ConnectionController::connectionStateChanged(Vpn::ConnectionState)` 同名，但属于不同类：

```cpp
// ConnectionController
void connectionStateChanged(Vpn::ConnectionState state);

// ConnectionUiController
void connectionStateChanged();
```

前者传递底层 VPN 状态，后者通知 QML 属性发生变化。

唯一值得注意的是：当前实现即使状态没有实际变化，也会无条件发送信号：

```cpp
emit connectionStateChanged();
```

因此它可能造成多余刷新。更严格的写法可以比较旧值：

```cpp
const bool oldConnected = m_isConnected;
const bool oldInProgress = m_isConnectionInProgress;
const QString oldText = m_connectionStateText;

// 更新状态...

if (oldConnected != m_isConnected ||
    oldInProgress != m_isConnectionInProgress ||
    oldText != m_connectionStateText) {
    emit connectionStateChanged();
}
```

不过当前写法通常是有意简化：连接状态变化时统一刷新所有相关 UI 属性。

## slot 是另外一个signal,没有函数体

connect(m_vpnConnection,
            &VpnConnection::connectionStateChanged,
            this,
            &ConnectionController::connectionStateChanged);
这里的slot 没看到有函数体
这里的 `&ConnectionController::connectionStateChanged` 不一定是传统意义上的 `slot`，它是一个“成员函数指针”。

在 `connectionController.h` 中应该有：

```cpp
signals:
    void connectionStateChanged(Vpn::ConnectionState state);
```

而 `VpnConnection` 中也有：

```cpp
signals:
    void connectionStateChanged(Vpn::ConnectionState state);
```

因此这段代码：

```cpp
connect(m_vpnConnection,
        &VpnConnection::connectionStateChanged,
        this,
        &ConnectionController::connectionStateChanged);
```

表示：

```text
VpnConnection 发出 connectionStateChanged(state)
        ↓
ConnectionController 直接转发同一个信号
```

它等价于：

```cpp
connect(m_vpnConnection,
        &VpnConnection::connectionStateChanged,
        this,
        [this](Vpn::ConnectionState state) {
            emit connectionStateChanged(state);
        });
```

所以 `ConnectionController::connectionStateChanged` 不需要函数体，因为它是 Qt 的 signal，而不是普通函数或显式实现的 slot。

大致结构是：

```cpp
class ConnectionController : public QObject
{
    Q_OBJECT

signals:
    void connectionStateChanged(Vpn::ConnectionState state);
};
```

调用链：

```text
VpnConnection::connectionStateChanged(state)
        ↓
ConnectionController::connectionStateChanged(state)
        ↓
ConnectionUiController::onConnectionStateChanged(state)
```

后续在 `ConnectionUiController` 构造函数中：

```cpp
connect(m_connectionController,
        &ConnectionController::connectionStateChanged,
        this,
        &ConnectionUiController::onConnectionStateChanged);
```

这里才真正调用了有函数体的处理函数：

```cpp
void ConnectionUiController::onConnectionStateChanged(
    Vpn::ConnectionState state)
{
    ...
}
```

需要区分：

```cpp
&Class::function
```

只是获取函数地址；对于 signal，Qt 元对象系统会负责发射和连接，不要求你实现函数体。

## m_vpnConnection->moveToThread(&m_vpnConnectionThread)

不是。`m_vpnConnection` 是 `VpnConnection` 对象，`m_vpnConnectionThread` 才是线程对象。

```cpp
m_vpnConnection.reset(new VpnConnection(...));

m_vpnConnection->moveToThread(&m_vpnConnectionThread);
m_vpnConnectionThread.start();
```

关系是：

```text
m_vpnConnectionThread
        │
        └── 承载
             VpnConnection
```

`VpnConnection` 本身继承自 `QObject`，不是线程：

```cpp
class VpnConnection : public QObject
```

## 事件循环在哪里？

事件循环由 `QThread::start()` 间接启动。

默认情况下，`QThread` 的内部执行流程相当于：

```cpp
void QThread::run()
{
    exec();
}
```

也就是：

```text
m_vpnConnectionThread.start()
        ↓
QThread::run()
        ↓
QThread::exec()
        ↓
事件循环运行
```

 Qt 默认的 `QThread::run()` 已经调用了事件循环。

## 为什么信号能在这个线程执行？

构造函数中：

```cpp
connect(this,
        &ConnectionController::openConnectionRequested,
        m_vpnConnection,
        &VpnConnection::connectToVpn,
        Qt::QueuedConnection);
```

发送信号：

```cpp
emit openConnectionRequested(...);
```

由于指定了 `Qt::QueuedConnection`，Qt 会把调用封装成事件，投递到 `m_vpnConnection` 所在线程的事件队列：
但这里显式写QueuedConnection是为了明确表达了设计要求
connectToVpn() 必须异步投递到 VPN 线程执行，不能直接调用
ConnectionController → UI 线程
VpnConnection        → VPN 线程
因为属于不同线程，所以其实也可不写，达到一样的效果,默认为
Qt::AutoConnection
表示：
根据当前线程关系自动决定。

Qt::QueuedConnection
表示：
无论当前线程关系如何，都排队调用。

对 VPN 连接这种可能耗时、涉及线程状态和底层 I/O 的操作，显式使用 Qt::QueuedConnection 更安全，也让代码意图更清楚。

```text
ConnectionController 所在线程
        │
        │ emit
        ▼
事件投递到 m_vpnConnectionThread
        │
        ▼
VpnConnection::connectToVpn()
```

因此 `connectToVpn()` 会在 VPN 线程执行。

同理：

```cpp
closeConnectionRequested
    → VpnConnection::disconnectFromVpn()

setConnectionStateRequested
    → VpnConnection::setConnectionState()

killSwitchModeChangedRequested
    → VpnConnection::onKillSwitchModeChanged()
```

## 需要注意的线程规则

### 1. `moveToThread()` 改变的是 QObject 的线程归属

```cpp
m_vpnConnection->moveToThread(&m_vpnConnectionThread);
```

它不会把对象变成线程，只是让该 QObject 的槽函数、定时器、事件处理归属于目标线程。

### 2. `VpnConnection` 必须在启动线程前移动

项目顺序是：

```cpp
m_vpnConnection.reset(new VpnConnection(nullptr, nullptr));
m_vpnConnection->moveToThread(&m_vpnConnectionThread);
m_vpnConnectionThread.start();
```

这是正确的。

### 3. 直接调用不会自动切线程

如果这样写：

```cpp
m_vpnConnection->connectToVpn(...);
```

它只是普通 C++ 函数调用，可能在当前线程执行，不会因为对象属于另一个线程而自动切换。

需要通过：

- 信号 + `Qt::QueuedConnection`
- `QMetaObject::invokeMethod(..., Qt::QueuedConnection)`

例如：

```cpp
QMetaObject::invokeMethod(
    m_vpnConnection,
    "disconnectFromVpn",
    Qt::QueuedConnection
);
```

## 状态信号为什么可以直接接收？

```cpp
connect(m_vpnConnection,
        &VpnConnection::connectionStateChanged,
        this,
        &ConnectionController::connectionStateChanged);
```

这里没有显式写 `Qt::QueuedConnection`，默认是 `Qt::AutoConnection`。

因为发送者和接收者属于不同线程，Qt 会自动选择队列连接：

```text
VpnConnection 线程
        ↓
queued signal
        ↓
UI 线程中的 ConnectionController
```

所以：

```text
VpnConnection 在 VPN 线程执行连接
ConnectionController 在 UI 线程接收状态
ConnectionUiController 在 UI 线程更新 QML
```

整体结构可以看成：

```text
UI 线程                         VPN 线程

ConnectionUiController
        ↓
ConnectionController
        │ emit queued
        └──────────────────────► VpnConnection
                                  │
                                  ▼
                              VpnProtocol
                                  │
                                  ▼
                                IPC/系统

ConnectionController ◄────────────┘
       状态信号
```

因此，项目没有自己写事件循环，是因为使用了 Qt `QThread` 默认提供的事件循环。

## 怎么看ConnectionController  是在ui线程

从创建位置和线程归属可以判断。
通常 Qt 应用启动流程是：
main()
  ↓
QApplication / QGuiApplication
  ↓
AmneziaApplication::init()
  ↓
CoreController
  ↓
ConnectionController
这个主线程就是 UI 线程。

## m_serversRepository

`m_serversRepository` 有用，但它本身不从服务端拉取配置。

它是本地的 `SecureServersRepository`，用于安全持久化管理 WireGuard/服务器配置，例如：

- 保存服务器列表、默认服务器、WireGuard Profile；
- 提供给旧的服务器管理、设置、连接控制器使用；
- `VpnConnection` 依赖它判断仓库是否初始化，并配合本地连接状态处理。

在当前零信任流程中，服务端配置由 `/api/user/vpnConfig` 获取；随后客户端把 JSON 转成 WireGuard 配置文本，再通过 `CoreController::connectWireGuardConfig()` 写入一个临时服务器条目到 `m_serversRepository`，最后复用原有 `ConnectionController → VpnConnection` 链路启动隧道。

断开 VPN 时，这个临时条目会删除。因此它当前的角色是“本地 WireGuard 配置与连接链路的适配层”，不是服务端配置仓库。

## 启动vpn 连接时，是从m_serversRepository  拿出配置传给tunnel接口吗

是的，当前实现是“先写入仓库，再从仓库读出，最后传给隧道守护进程”。

调用链：

```text
POST /api/user/vpnConfig（或 Debug 的 defaultconf.conf）
  → Portal::startVpn(config)
  → CoreController::connectWireGuardConfig(config)
      → m_serversRepository->addServer / editServer
  → ConnectionController::openConnection(serverId)
      → m_serversRepository->wireGuardProfile(serverId)  ← 实际读回配置
      → prepareConnection() 组装 vpnConfiguration
      → openConnectionRequested(serverId, vpnConfiguration)
  → VpnConnection::connectToVpn(serverId, vpnConfiguration)
  → WireguardProtocol::startMzImpl()
  → LocalSocketController::activate(rawConfig)
  → 本地 socket 写入 {"type":"activate", ...} 给隧道/守护进程
```

关键位置：

- 网关配置请求、转换并启动连接：[portalController.cpp](/C:/Users/2004l/source/repos/caelispect/client/portal/portalController.cpp:775)、[portalController.cpp](/C:/Users/2004l/source/repos/caelispect/client/portal/portalController.cpp:845)
- 配置写入 `m_serversRepository`，并进入通用连接流程：[coreController.cpp](/C:/Users/2004l/source/repos/caelispect/client/core/controllers/coreController.cpp:182)
- 从仓库读取 WireGuard Profile 并组装隧道配置：[connectionController.cpp](/C:/Users/2004l/source/repos/caelispect/client/core/controllers/connectionController.cpp:42)
- 发出异步连接请求：[connectionController.cpp](/C:/Users/2004l/source/repos/caelispect/client/core/controllers/connectionController.cpp:65)，信号连接位置：[connectionController.cpp](/C:/Users/2004l/source/repos/caelispect/client/core/controllers/connectionController.cpp:24)
- 接收配置、创建并启动 WireGuard 协议对象：[vpnConnection.cpp](/C:/Users/2004l/source/repos/caelispect/client/vpnConnection.cpp:155)
- 调用隧道实现：[wireGuardProtocol.cpp](/C:/Users/2004l/source/repos/caelispect/client/core/protocols/wireGuardProtocol.cpp:70)
- 转换字段并经本地 Socket 下发 `activate`：[localsocketcontroller.cpp](/C:/Users/2004l/source/repos/caelispect/client/mozilla/localsocketcontroller.cpp:138)、[localsocketcontroller.cpp](/C:/Users/2004l/source/repos/caelispect/client/mozilla/localsocketcontroller.cpp:519)

补充一点：`m_serversRepository` 不负责从服务端拉配置；它是本地安全 Profile 仓库。服务端配置由 Portal 层拿到后临时写入该仓库，借用原有的通用 VPN 连接通道。`VpnConnection::connectToVpn()` 本身不会再读取 Profile，它只接收已经组装好的 `vpnConfiguration`。
