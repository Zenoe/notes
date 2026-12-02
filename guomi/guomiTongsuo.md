## Tongsuo 是否在 TLCP 下正确支持 exporter

采用的是原版本加兼容补丁，没有升级版本号

### 客户端

- **铜锁补丁**：[tongsuo-8.5-tlcp-exporter.patch](C:/Users/2004l/source/repos/caelispect/cmake/patches/tongsuo-8.5-tlcp-exporter.patch)，允许真正的 NTLS/TLCP 连接调用 Exporter。
- **独立构建依赖**：[gm_tunnel_build.cmake (line 3)](C:/Users/2004l/source/repos/caelispect/cmake/gm_tunnel_build.cmake:3) 默认使用 `out/tongsuo-8.5-install`；GM helper 从 `TONGSUO_ROOT` 链接铜锁。
- **实际调用**：[tongsuoTransport.cpp (line 170)](C:/Users/2004l/source/repos/caelispect/client/tlcp/tongsuoTransport.cpp:170) 调用 `SSL_export_keying_material`。
- **Conan 依赖**：[conanfile.py (line 26)](C:/Users/2004l/source/repos/caelispect/conanfile.py:26) 仍是普通 `openssl/3.6.2`，与 GM helper 的铜锁依赖分开。

当前铜锁版本仍显示 **8.5.0-pre2 / OpenSSL 3.5.4**。本机修补库已通过真实 TLCP Exporter 测试；但换一台机器重新构建时，**仍需准备已修补的铜锁库，仅执行 Conan install 不会自动获得这项支持**。

#### tongsuo 库
tongsuo-8.5-src/	Tongsuo 8.5.0-pre2 源码及编译中间文件	当前版本，已应用 TLCP Exporter 补丁
tongsuo-8.5-install/	8.5 编译安装后的头文件、静态库等	当前客户端实际使用的依赖


源码目录中的 Git 配置确认来源都是 https://github.com/Tongsuo-Project/Tongsuo.git，分别拉取 8.4.0 和 8.5.0-pre2 标签。

现有工程构建脚本不会自动下载或编译铜锁本身。 [gm_tunnel_build.cmake](C:/Users/2004l/source/repos/caelispect/cmake/gm_tunnel_build.cmake) 默认查找 out/tongsuo-8.5-install，用其中的头文件和库，独立编译国密 helper。铜锁本身此前通过 perl Configure、`nmake build_libs`、`nmake install_dev` 手动构建。

#### 应用了支持Exporter的补丁
需要分别确认 **源码已修改**和**编译出的库实际生效**。

**1. 检查源码**

当前 [ssl_lib.c](C:/Users/2004l/source/repos/caelispect/out/tongsuo-8.5-src/ssl/ssl_lib.c:3921) 的 `SSL_export_keying_material()` 中已有：

```cpp
|| (sc->version < TLS1_VERSION && sc->version != DTLS1_BAD_VER
#ifndef OPENSSL_NO_NTLS
    && !SSL_CONNECTION_IS_NTLS(sc)
#endif
   ))
```

其中新增的 `!SSL_CONNECTION_IS_NTLS(sc)`，允许真正的 TLCP/NTLS 连接通过版本检查。这与仓库中的[补丁文件](C:/Users/2004l/source/repos/caelispect/cmake/patches/tongsuo-8.5-tlcp-exporter.patch)一致。

**2. 验证实际链接库**

源码修改后仍需重建库、重链程序，再运行真实 TLCP 测试：

```powershell
$env:PATH = "D:\Qt\6.10.3\msvc2022_64\bin;" + $env:PATH

ctest --test-dir out/merge-cleanwg-20261015/tlcp-debug `
  -R "^tlcp_certificate_tests$" --output-on-failure
```

该测试建立双向证书验证的 TLCP 连接，检查客户端和服务端 Exporter 输出一致，并验证不同 context、不同连接的隔离。

已有记录：

- [补丁前](C:/Users/2004l/source/repos/caelispect/out/exporter-20261030/unpatched-exporter.txt)：握手成功，Exporter 失败。
- [补丁后](C:/Users/2004l/source/repos/caelispect/out/exporter-20261030/final-native-tests.log)：包含真实 Exporter 验证的证书测试通过。

当前 `tongsuo-8.5-install/lib/libssl.lib` 的 SHA256 也与当时验证过的产物一致：

```text
E2AFD41260B30318B489DCFF74F01FB66353F0D1E26A4714D1856B9E4146F452
```

因此，当前有源码、产物指纹和真实握手测试三项证据；仅看版本号或存在 Exporter 函数符号是不够的。
### 服务端
LD_LIBRARY_PATH=/root/guomi/gateway/tongsuo-exporter-stage1-src \
./build-debug/hvpn-server --config /root/guomi/gateway/production-server/pki-lab-20260928/server.conf


`/opt/tongsuo/lib64` 旧铜锁库

/root/guomi/gateway/tongsuo-exporter-stage1-src 新铜锁库

/root/guomi/gateway/tongsuo-exporter-stage1-src/apps/openssl version -a
```

以上命令输出的两份库的版本字符串完全相同，但实际代码不同没有体现出来

确认**网关进程实际加载**了哪个版本，查看它的内存映射：

```
grep -E 'lib(ssl|crypto)\.so' /proc/$(pgrep -xo hvpn-server)/maps
```

```
cd /root/guomi/gateway/production-server

LD_LIBRARY_PATH=/root/guomi/gateway/tongsuo-exporter-stage1-src \
./build-debug/hvpn-server \
--config /root/guomi/gateway/production-server/pki-lab-20260928/server.conf
```

## Exporter 方案：它减少应用层秘密分发

指的是：**不再把 UDP 密钥的“种子秘密”放进业务协议消息中发送给对方。**

当前实现：

```text
服务端生成 32 字节秘密
    ↓
把秘密装进 DATA_OFFER
    ↓ 经 TLCP 加密传输
客户端取出秘密
    ↓
双方分别派生 UDP 密钥
```

这里传输已经受到 TLCP 保护，**不是明文泄露**。但应用代码仍需要负责秘密的装包、发送缓冲、接收解析、临时存储和清理。

Exporter 方案：

```text
服务端的 TLCP 会话 ── exporter(label, context) ──→ 密钥材料
客户端的 TLCP 会话 ── exporter(label, context) ──→ 相同密钥材料
```

双方利用握手后已共享的密码状态，各自在本地计算。网络上只需协商用途标签、上下文、密钥版本等参数，**不需要在 `DATA_OFFER` 中携带那 32 字节秘密**。

所以，“减少应用层秘密分发”主要是减少秘密在协议载荷、收发缓冲和解析流程中的流转。派生后的 UDP 密钥仍需在本机安全保存、使用和清理。

## 当前UDP 密钥产生方式

当前 UDP 密钥由**VPN 服务端生成随机秘密，再通过 TLCP 安全通道交给客户端，双方派生得到**。

具体流程：

1. **服务端生成随机材料**

   - 32 字节秘密值：Tongsuo `RAND_priv_bytes()`。
   - 32 字节随机盐值：`RAND_bytes()`。
   - 每次新会话重新生成。

2. **通过 TLCP 下发**
   随 `DATA_OFFER` 消息发送给客户端。它在 TLCP 加密连接内部传输，不通过 UDP 明文发送。

3. **双方使用 HKDF-SM3 派生**
   输入为上述秘密、盐值，以及协议版本、`session_id` 等上下文，分别得到：

   | 用途                     | 长度      |
   | ------------------------ | ---------:|
   | 客户端 → 服务端 SM4 密钥 | 16 字节   |
   | 服务端 → 客户端 SM4 密钥 | 16 字节   |
   | 每个方向的 nonce 前缀    | 各 4 字节 |

   不同方向使用不同派生标签，保证收发密钥分离。

4. **UDP 使用 SM4-GCM**
   每包的 12 字节 nonce 为：

   ```text
   4 字节方向前缀 + 8 字节网络序 sequence
   ```

   协议头参与认证，并附带 16 字节认证标签。

所以，**控制中心返回的 WireGuard 私钥、公钥，以及用户 token，都不用于生成 UDP 密钥**。当前也不是从 TLCP exporter 派生，而是通过 TLCP 分发独立随机秘密。

实现见 [udp_cipher.cpp](C:/Users/2004l/source/repos/caelispect/gateway/production-server/src/crypto/udp_cipher.cpp:8)。当前密钥期限为 10 分钟，提前 30 秒触发重连，重新生成整套密码状态。

## 业界sslvpn 数据通道密钥是如何生成,是不是从控制通道导出而不是当前通过随机材料生成

**从控制通道通过 TLS Exporter 导出数据密钥，是业界已有的做法，但并非所有 SSL VPN 都采用。**通过安全控制通道交换独立随机材料，再派生数据密钥，同样有实际应用。

以 OpenVPN 为例，官方文档明确列出两种方式：

| 方式              | 数据密钥来源                                                                                         |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| 传统方式          | 双方通过 TLS 交换随机材料，再通过 PRF 派生                                                           |
| TLS Exporter 方式 | 协商 `key-derivation tls-ekm`，通过 RFC 5705 exporter 派生，使用专用标签 `EXPORTER-OpenVPN-datakeys` |

因此，当前项目采用的“随机秘密经 TLCP 传输，再派生 UDP 密钥”这一思路本身并不罕见；但它的具体协议设计与 OpenVPN 并不相同。[OpenVPN 官方密钥生成说明](https://build.openvpn.net/doxygen/key_generation.html)

**Exporter 的“导出”不是把 TLS 控制通道的加密密钥拿来给 UDP 复用。**它通过标准接口，以 TLS 会话秘密、用途标签和上下文生成独立密钥材料。两端在本地计算出相同结果，不需要把这份秘密作为应用层消息发送。[RFC 8446 §7.5](https://www.rfc-editor.org/rfc/rfc8446.html#section-7.5)

对当前项目，两种流程的区别是：

```text
当前：
服务端随机秘密 + salt
    → 通过 TLCP 的 DATA_OFFER 下发
    → HKDF-SM3
    → 两个方向的 SM4 密钥及 nonce 前缀

Exporter 方案：
已建立的 TLCP 会话秘密 + 专用 label + 会话上下文
    → Exporter
    → 派生两个方向的 SM4 密钥及 nonce 前缀
```

**对后续生产版本，我倾向于优先评估 Exporter 方案**：它减少应用层秘密分发，并让 UDP 密钥与当前控制连接建立明确的密码学绑定。不过实施前必须确认：

- 使用的 **Tongsuo 版本是否在 TLCP 下正确支持 exporter**；不能仅凭存在 `SSL_export_keying_material()` 就认定可用。
- 客户端与服务端对 label、上下文字节编码、派生算法及输出长度有一致契约和测试向量。
- 密钥更新有独立的 epoch、双向确认、旧新密钥短暂重叠及重放窗口管理。

还有两个容易混淆的点：

- **换成 exporter 不会自动消除每 9 分 30 秒的重连。**无断流换钥仍需单独实现协议。
- **Exporter 不会自动增加前向保密性。**这仍取决于 TLCP 实际协商的密钥交换套件；不能把同一会话下换标签派生新密钥，等同于进行了新的临时密钥交换。

## 可以去掉 `DATA_OFFER` 中的秘密材料，但不一定能去掉整条消息

当前它还承载 UDP 端点、密码套件、密钥版本、MTU、密钥有效期及报文数量限制等参数。Exporter 只解决双方如何得到相同的秘密，不负责下发这些配置。

可以选择：

- **保留 `DATA_OFFER`**：删除随机秘密和 salt，保留数据通道参数；双方根据约定的 exporter label 和上下文派生密钥。
- **合并到 `PLAN_SNAPSHOT`**：把上述参数放入新版完整配置，再删除独立 `DATA_OFFER`。这样确实能减少一条控制消息，但需要客户端与服务端共同升级协议。

我更建议先保留消息完成 exporter 迁移，降低改动范围。无论是否合并，**配置确认和 UDP 路径绑定仍然需要**；它们用于确认客户端配置成功，以及实际 UDP 端点可达。

## Exporter 派生方式

这条链路里各步骤的作用是：

1. **`SSL_export_keying_material`**：从已建立的 TLCP 连接导出 32 字节应用专用秘密；双方使用相同的 label、context 等参数，得到一致的结果。
2. **HKDF**：进一步派生 UDP 使用的 SM4 密钥和 nonce 前缀，最好通过不同标签区分上下行方向。
3. **GCM 确认消息**：验证双方确实获得了匹配的密钥和参数，确认成功才允许进入 `SessionActive`。

因此，按你提供的描述，`hello-vpn` 使用的是 **TLCP exporter → UDP 密钥派生**；而我刚才核对的 `production-server` 当前代码使用的是 **随机秘密 → TLCP 下发 → UDP 密钥派生**。两个工程目前采用了不同方案。

另外，**4 字节 nonce 前缀不是完整 nonce**，通常还要结合报文 sequence 构造完整 nonce，并保证同一密钥下不会重复。确认消息也必须遵守这个要求。

## Exporter 派生	随机秘密经 TLCP 下发

**对于你这个“TLCP 控制面＋独立 UDP 数据面”的产品，我更倾向于 Exporter 派生方案。** 前提是先确认所用铜锁版本、TLCP 套件和客户端库对 exporter 的实现一致，并完成互操作测试。

两种方案都可以被正确实现，但各自需要承担的设计工作不同：

| 对比                     | Exporter 派生                          | 随机秘密经 TLCP 下发                     |
| ------------------------ | -------------------------------------- | ---------------------------------------- |
| 密钥材料来源             | 已建立的安全连接                       | 服务端密码学安全随机源                   |
| 与控制连接的绑定         | 来源天然关联该连接，仍需加入应用上下文 | 需要通过协议显式绑定会话、方向和代次     |
| 是否在应用消息中传输秘密 | 不需要                                 | 需要在加密控制通道中传输                 |
| 秘密接触范围             | exporter 与派生逻辑                    | 还涉及消息编码、发送队列、接收缓冲和解析 |
| 对底层库的要求           | 必须验证 TLCP exporter 的支持和语义    | 有可靠的 TLCP 安全读写能力即可           |
| 适合你当前架构           | **更合适**                             | 可行，但需要更多协议设计和审计           |

Exporter 本身就是为“使用 TLS 建立密钥，再将派生材料用于其他用途”而设计的接口。它避免直接复用控制通道的记录层密钥，也减少了应用层分发秘密的环节。[RFC 5705](https://www.rfc-editor.org/rfc/rfc5705.html)

不过，**产品级不能只靠选择 exporter 来保证**。你现有 `hello-vpn` 的思路可以保留，但迁移时至少要把以下几件事做严谨：

- **上下文绑定**：派生输入包含协议版本、会话 ID、数据通道套件和密钥代次；使用固定、明确的应用 label。
- **方向隔离**：分别派生客户端→服务端、服务端→客户端的密钥和 nonce 前缀。
- **密钥确认隔离**：确认消息使用专用派生密钥，或经过明确设计的 nonce 空间，防止与业务数据重复使用 nonce。
- **在线更新**：通过控制面协商新代次，确认后切换；旧代次只保留有限接收窗口，随后销毁。不能只是把 sequence 清零后继续使用旧密钥。
- **生命周期限制**：同时约束时间和使用量；重复确认、乱序更新、更新超时、重连都要有确定行为。

还有两点需要区分：

**Exporter 不会自动带来前向保密。** 这一性质主要取决于 TLCP 握手所用的密钥交换方式；单纯从同一根秘密派生下一代密钥，也不等于完成了一次新的临时密钥交换。

**Exporter 也不会自动解决周期性断线。** 当前每 9 分 30 秒重连，是密钥更新状态机的实现选择。更换密钥来源之后，仍需实现在线更新，才能避免这个中断。

所以我的判断是：**生产服务端可以优先沿用 `hello-vpn` 的 exporter 技术路线，但重新实现清晰的密钥派生、确认和更新模块。** 当前随机分发方案不是天然不安全，只是对于你已经具备 exporter 经验的项目，它增加了没有明显必要的秘密分发环节。至于国密认证边界，仍需核对适用规范及实际密码模块，不能把 RFC 的 TLS exporter 直接视为 TLCP 合规依据。
