## createDingTalkWebHost 传递的是什么参数
传的是 `DingTalkWebHost::Callbacks`，即原生 WebView2 宿主回调集合，不是钉钉二维码参数。

结构大致是：

```cpp
struct Callbacks {
    std::function<void()> ready;
    std::function<void(const QString &redirectUrl,
                       const QString &authCode,
                       const QString &state)> completed;
    std::function<void(const QString &message)> failed;
};
```

当前传入的三个回调分别表示：

| 回调 | 触发时机 | 当前处理 |
|---|---|---|
| `ready` | 钉钉 SDK 和二维码视图初始化完成 | 关闭加载状态，显示“请使用钉钉扫描二维码” |
| `completed` | 扫码成功，SDK 返回回调地址/授权码/state | 调用 `handleDingTalkCompletion()`，校验后请求 exchange 接口 |
| `failed` | WebView2、SDK 或二维码页面加载失败 | 清除加载状态，在登录页展示错误信息 |

真正由网关返回、传给 WebView2 的二维码参数是另一个对象 `DingTalkQrPageParameters`，例如：

```cpp
{
    mode,
    sdkUrl,
    clientId,
    redirectUri,
    state,
    scope,
    responseType
}
```

它是在调用：

```cpp
m_dingTalkWebHost->show(..., parameters);
```

时传入的。

## 整理钉钉扫码的详细流程，从开始到结束
钉钉扫码完整流程如下。

```text
用户点击“扫码登录”
        │
        ▼
QML 调用 AuthController.startDingTalkQr(providerId, window, x, y, w, h)
        │
        ├─ 校验 providerId 对应的认证源类型必须为 DINGTALK
        ├─ 获取本机 deviceId
        ├─ 记录原生 WebView2 的宿主窗口和二维码显示区域
        │
        ▼
POST /api/auth/external/{id}/client/qrcode
Body: { "deviceId": "设备唯一标识" }
不携带 X-SPA-Ticket
        │
        ▼
服务端返回二维码 SDK 参数
        │
        ├─ mode = modern
        ├─ sdkUrl = https://g.alicdn.com/...
        ├─ clientId
        ├─ redirectUri
        ├─ state
        ├─ scope
        ├─ responseType
        └─ expiresIn
        │
        ▼
客户端校验参数
        │
        ├─ sdkUrl 必须是 HTTPS 且主机为 g.alicdn.com
        ├─ redirectUri 必须是 HTTPS
        ├─ clientId / state 不能为空
        └─ 仅支持 modern 模式
        │
        ▼
创建并显示 Windows 原生 WebView2
        │
        ├─ WebView2 以主窗口 HWND 为父窗口
        ├─ 根据 QML 坐标及 DPI 设置二维码区域位置
        ├─ 加载客户端生成的内存 HTML 页面
        └─ 页面动态加载 ddlogin.js
        │
        ▼
HTML 调用 DTFrameLogin(...)
        │
        ├─ client_id = clientId
        ├─ redirect_uri = encodeURIComponent(redirectUri)
        ├─ scope = scope
        ├─ response_type = responseType
        ├─ state = state
        └─ prompt = consent
        │
        ▼
钉钉二维码显示，用户手机扫码并确认
        │
        ▼
ddlogin.js 成功回调
        │
        ├─ 得到 redirectUrl
        ├─ 从 URL Query 读取 authCode，兼容 code
        └─ 读取 state
        │
        ▼
Web 页面通过 window.chrome.webview.postMessage(...) 发送给 C++
        │
        ▼
C++ 调用 handleDingTalkCompletion(...)
        │
        ├─ 校验回调地址的 scheme / host / port / path 与 redirectUri 一致
        ├─ 校验 authCode 非空
        └─ 校验回调 state 与二维码接口返回的 state 完全一致
        │
        ▼
隐藏 WebView2，停止二维码过期定时器
        │
        ▼
POST /api/auth/external/{id}/client/exchange
Headers:
  Content-Type: application/json
  X-SPA-Ticket: {ticket}

Body:
{
  "deviceId": "...",
  "state": "...",
  "authCode": "..."
}
        │
        ▼
服务端返回认证结果
        │
        ├─ 正常 access_token
        │       └─ 保存 access_token，进入后续 VPN 连接流程
        │
        ├─ mfa_required = true
        │       └─ 进入现有 MFA 页面及验证流程
        │
        └─ terminal_activation_required = true
                └─ 进入现有终端激活页面及授权码流程
```

二维码过期流程：

```text
expiresIn 到期前约 1 秒
        │
        ▼
二维码定时器触发
        │
        ├─ 当前没有其他认证请求
        │       └─ 重新请求 /client/qrcode，生成新二维码
        │
        └─ 当前 m_busy = true
                └─ 1 秒后再次检查，空闲后刷新二维码
```

SPA ticket 过期流程：

```text
/client/exchange 返回：
message = "SPA ticket 无效或已失效"
        │
        ▼
保留 providerId、deviceId、state、authCode
        │
        ▼
触发现有 SPA 重新发现流程
        │
        ▼
SPA 成功返回新网关地址和新 ticket
        │
        ▼
自动重新调用 /client/exchange
        │
        └─ 使用新的 X-SPA-Ticket 完成扫码登录
```

异常处理：

- 二维码接口失败：在扫码区域显示错误，可点击“重新获取二维码”。
- WebView2 Runtime 或 SDK 加载失败：隐藏原生二维码并显示失败原因。
- `state` 不匹配、回调地址不匹配、缺少 `authCode`：拒绝登录，要求刷新二维码。
- 用户切换到账号登录、手机登录、MFA 或终端激活：关闭并隐藏 WebView2 扫码页面。
- 日志会记录接口、HTTP 状态和结果；`deviceId`、`state`、`authCode`、ticket 会脱敏。

## 精确到函数级别
函数级流程如下（按实际调用顺序）。

```text
PageAuthentication.qml
└─ 用户点击“扫码登录” Tab
   └─ root.selectedMode = "qr"
      └─ onSelectedModeChanged
         └─ dingTalkStartTimer.restart()

PageAuthentication.qml
└─ dingTalkStartTimer.onTriggered
   └─ root.syncDingTalkQrViewport(true)
      ├─ qrSurface.mapToItem(null, 0, 0)
      └─ AuthController.startDingTalkQr(
             root.qrProvider.id,
             root.Window.window,
             x, y, width, height)
```

控制器开始二维码流程：

```text
Controller::startDingTalkQr(...)
├─ Controller::updateDingTalkQrViewport(...)
│  ├─ QObject* 转 QWindow*
│  ├─ 通过 QWindow::devicePixelRatio() 转换为物理像素
│  ├─ 保存 m_dingTalkParentWindowId
│  └─ 保存 m_dingTalkBounds
│
├─ 校验 m_providers 中 providerId 对应 type == "DINGTALK"
├─ 校验 m_dingTalkWebHost、宿主 HWND、二维码区域有效
├─ Controller::clearDingTalkQrState()
├─ 设置：
│  ├─ m_dingTalkProviderId
│  └─ m_dingTalkActive = true
│
└─ Controller::requestDingTalkQr()
```

获取二维码参数：

```text
Controller::requestDingTalkQr()
├─ spa::DeviceIdentityProvider::current(...)
│  └─ currentDeviceId(...)
│     └─ 获取 deviceId
│
├─ 设置：
│  ├─ m_dingTalkDeviceId
│  ├─ m_dingTalkQrLoading = true
│  └─ m_dingTalkQrReady = false
│
├─ m_dingTalkWebHost->close()
├─ Controller::setBusy(true)
├─ Controller::setStatus("正在获取钉钉二维码…", "info")
│
├─ Controller::createRequest(
│      "/auth/external/{providerId}/client/qrcode")
│  └─ Controller::apiUrl(...)
│     └─ 形成 /api/auth/external/{providerId}/client/qrcode
│
├─ Controller::logRequest("dingtalk-qrcode", ...)
├─ QNetworkAccessManager::post(request, body)
│
└─ Controller::handleReply(reply, "dingtalk-qrcode", successCallback)
```

收到二维码参数：

```text
Controller::handleReply(...)
└─ 成功时调用 requestDingTalkQr() 内的 successCallback
   ├─ 读取 response.data：
   │  ├─ mode
   │  ├─ sdkUrl
   │  ├─ clientId
   │  ├─ redirectUri
   │  ├─ state
   │  ├─ scope
   │  ├─ responseType
   │  └─ expiresIn
   │
   ├─ 校验：
   │  ├─ mode == "modern"
   │  ├─ sdkUrl 是 https://g.alicdn.com/...
   │  ├─ redirectUri 是 HTTPS
   │  ├─ clientId 非空
   │  └─ state 非空
   │
   ├─ 保存：
   │  ├─ m_dingTalkState
   │  ├─ m_dingTalkRedirectUri
   │  └─ m_dingTalkQrExpiresAtMsecs
   │
   ├─ m_dingTalkExpiryTimer->start(expiresIn * 1000 - 1000)
   │
   └─ m_dingTalkWebHost->show(
          m_dingTalkParentWindowId,
          m_dingTalkBounds,
          parameters)
```

Windows 原生 WebView2：

```text
WebView2Host::show(...)
└─ WebView2Host::State::show(...)
   ├─ 保存 HWND、bounds、DingTalkQrPageParameters
   ├─ 若无 environment
   │  └─ State::createEnvironment()
   │     └─ CreateCoreWebView2EnvironmentWithOptions(...)
   │        └─ 回调 State::createController()
   │
   ├─ 若无 controller
   │  └─ State::createController()
   │     └─ ICoreWebView2Environment::CreateCoreWebView2Controller(...)
   │        ├─ State::configureWebView()
   │        ├─ State::applyBounds()
   │        └─ State::loadPendingPage()
   │
   └─ 已有 controller
      ├─ State::applyBounds()
      └─ State::loadPendingPage()
```

WebView2 内部页面与钉钉 SDK：

```text
WebView2Host::State::loadPendingPage()
├─ 用 redirectUri 构造 wrapperUrl
│  └─ 添加 caelispectNativeQr={UUID}
│
├─ buildPageHtml(parameters)
│  └─ 生成内存 HTML：
│     ├─ 注入 mode / sdkUrl / clientId / redirectUri / state 等参数
│     ├─ 动态加载 ddlogin.js
│     └─ 调用 window.DTFrameLogin(...)
│
├─ ICoreWebView2::AddWebResourceRequestedFilter(wrapperUrl, DOCUMENT)
└─ ICoreWebView2::Navigate(wrapperUrl)
```

WebView2 事件处理：

```text
State::configureWebView()
├─ add_WebResourceRequested(...)
│  └─ 当请求 wrapperUrl
│     └─ 用 State::pageHtml 创建内存 HTTP 响应
│
├─ add_WebMessageReceived(...)
│  └─ 接收 window.chrome.webview.postMessage(...)
│     ├─ type == "ready"
│     │  └─ callbacks.ready()
│     │     └─ Controller 构造函数中的 ready lambda
│     │        ├─ m_dingTalkQrLoading = false
│     │        ├─ m_dingTalkQrReady = true
│     │        └─ emit dingTalkQrStateChanged()
│     │
│     ├─ type == "completed"
│     │  └─ callbacks.completed(redirectUrl, authCode, state)
│     │     └─ Controller::handleDingTalkCompletion(...)
│     │
│     └─ type == "error"
│        └─ callbacks.failed(message)
│           └─ Controller 构造函数中的 failed lambda
│              ├─ 清理 loading / ready 状态
│              └─ Controller::setStatus(message, "error")
│
├─ add_NavigationStarting(...)
│  └─ 阻止非 wrapperUrl 的顶层跳转
│
└─ add_NewWindowRequested(...)
   └─ 阻止 SDK 打开新窗口
```

扫码成功、校验并交换会话：

```text
Controller::handleDingTalkCompletion(redirectUrl, authCode, state)
├─ 校验：
│  ├─ m_dingTalkActive
│  ├─ m_busy == false
│  ├─ redirectUrl 的 scheme / host / port / path
│  │  与 m_dingTalkRedirectUri 一致
│  ├─ authCode 非空
│  └─ state == m_dingTalkState
│
├─ 构造 m_pendingDingTalkExchangeBody：
│  {
│    "deviceId": m_dingTalkDeviceId,
│    "state": state,
│    "authCode": authCode
│  }
│
├─ m_dingTalkExpiryTimer->stop()
├─ m_dingTalkWebHost->close()
└─ Controller::submitDingTalkExchange(false)
```

调用 exchange：

```text
Controller::submitDingTalkExchange(automaticRetry)
├─ 设置：
│  ├─ m_dingTalkExchangeInFlight = true
│  ├─ m_externalLoginPending = true
│  └─ Controller::setBusy(true)
│
├─ Controller::createRequest(
│      "/auth/external/{providerId}/client/exchange",
│      {},
│      true)
│  └─ includeSpaTicket = true
│     └─ 加入 X-SPA-Ticket
│
├─ QNetworkAccessManager::post(request, m_pendingDingTalkExchangeBody)
│
└─ Controller::handleReply(
      reply,
      "dingtalk-exchange",
      successCallback)
```

exchange 成功后：

```text
dingtalk-exchange successCallback
├─ m_dingTalkExchangeInFlight = false
├─ 清空 m_pendingDingTalkExchangeBody
├─ 从 response.data.user 提取：
│  ├─ username
│  ├─ userName
│  ├─ loginName
│  └─ userId
│
├─ 保存为 m_externalUserScope
├─ Controller::clearDingTalkQrState(false)
└─ Controller::processLoginSuccess(response)
```

复用统一登录完成逻辑：

```text
Controller::processLoginSuccess(response)
├─ terminal_activation_required == true
│  └─ 设置终端激活状态
│     └─ QML 进入终端激活面板
│
├─ mfa_required == true
│  └─ Controller::beginMfaAuthentication(data)
│     ├─ m_mfaExternalLogin = m_externalLoginPending
│     ├─ 保存 m_externalUserScope 到 m_mfaUsername
│     └─ Controller::loadMfaChallenge()
│
└─ 普通登录成功
   └─ Controller::completeAuthenticatedLogin()
      ├─ 外部登录不更新“记住密码”
      ├─ 设置 m_recentUserScope
      ├─ Controller::setAuthenticated(true)
      └─ emit loginSucceeded()
```

SPA ticket 失效时：

```text
Controller::handleReply(...)
└─ operation == "dingtalk-exchange"
   且 isSpaTicketFailure(response) == true
   ├─ m_spaTicketPending = false
   ├─ 清除旧 m_spaTicket
   ├─ m_waitingForSpaRefresh = true
   ├─ emit spaTicketRefreshRequired()
   └─ SPA 流程成功后：
      Controller::configureGateway(...)
      └─ 发现：
         ├─ m_waitingForSpaRefresh == true
         └─ m_pendingDingTalkExchangeBody 非空
         └─ Controller::submitDingTalkExchange(true)
```

二维码过期时：

```text
m_dingTalkExpiryTimer.timeout
├─ !m_dingTalkActive
│  └─ return
│
├─ m_busy == true
│  └─ m_dingTalkExpiryTimer->start(1000)
│
└─ m_busy == false
   └─ Controller::requestDingTalkQr()
```
