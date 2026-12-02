## 目录管理
https://lxz.xuanyue.com.cn:8443: 79f91320a95e525b42ca686ba5f79b678078ed43ee1c7266433346ee708606d2
<客户端可执行文件所在目录>/pki/
└── centers/
    └── <控制中心 origin 的 SHA-256>/
        └── <设备 ID 的 SHA-256>/
            ├── current.json
            └── versions/
                └── <证书版本 UUID，32 位小写十六进制，无连字符>/
                    ├── client_sign.crt / client_sign.key / client_sign.csr
                    ├── client_enc.crt  / client_enc.key  / client_enc.csr
                    ├── ca.crt
                    ├── ca.crl
                    └── enrollment.json

证书版本 UUID v4，格式化后为 32 个小写十六进制字符，没有连字符。客户端用它作为 versions/ 下的目录名，并在保存成功后把它写入 current.json 的 version 字段
## 服务器签发的双证书或吊销列表校验失败
因为系统时钟问题，客户端PC的时间比签发时间要早2秒导致的，同步好时间后正常
verifyTimeUtc= 2026-11-26T10:58:29+00:00 crlLastUpdateUtc= 2026-11-26T10:58:31+00:00 crlAheadSeconds= 2
## 调试过程
遇到了三个先后暴露的问题。其中，最后反复出现的 `error=8`，根因是客户端在验签时重新编码了 CRL，改变了被签名的数据。

整个过程对应如下。

| 阶段 | 表现 | 原因 |
|---|---|---|
| 字段检查 | “服务器返回的国密证书信息无效” | 把证书 CN 当成 DNS 主机名校验，拒绝了 `ztrust GM Gateway` 中的空格 |
| 签名检查 | 错误码 `8`、`7` | SM2 验签需要显式处理签名时使用的 ID |
| 双证书连续检查 | 补上 ID 后仍报 `8` | CRL 查询触发内存排序，客户端重新编码后得到的字节与原签名字节不同 |

错误码 `7` 表示**证书签名验证失败**，`8` 表示 **CRL 签名验证失败**。它们只指出失败的位置，仅凭错误码无法直接认定是 ID、密钥或编码问题。

**SM2 ID 为什么会影响验签**

SM2 签名除了使用私钥、消息和 SM3，还会把一个身份参数 ID 纳入摘要计算。简化理解，签名输入中的摘要为：

```text
ZA = SM3(ID、公钥、曲线参数等)
消息摘要 = SM3(ZA || 待签名数据)
```

签名和验签双方即使使用相同的公钥、相同的消息，只要 ID 不一致，摘要也会不同，签名就验证失败。这里的 SM2 ID 与接口中的 `deviceId` 是两个参数。当前兼容处理中显式使用的是 `1234567812345678`。OpenSSL 提供了相应的 ID 设置接口。[OpenSSL SM2 文档](https://docs.openssl.org/3.6/man7/EVP_PKEY-SM2/)

之前 CRL 验签没有显式设置这个 标准ID(1234567812345678)，依赖 OpenSSL 3 的默认行为，使用的是空 ID。
但生成 CSR 时，客户端已经显式使用了 1234567812345678。这次补的是 CRL 验签的 ID 兼容处理。

之前第一次只补了 CRL 的标准 ID 验签，随后出现 `7`，才补上证书签名的对应处理。这解决了 ID 兼容路径，但当时测试使用空 CRL，遗漏了多条吊销记录带来的另一个问题。

**最后一次 CRL 错误的具体机制**

CRL 可以简化为下面的结构：

```text
CRL
├─ TBSCertList       被签名的数据，包含签发者、时间、吊销记录等
├─ 签名算法
└─ 签名值
```

CA 签的是 `TBSCertList` 的 DER 编码字节。因此，验签必须使用签发时的那些字节。

假设服务端签发时，吊销记录按下面的顺序存放：

```text
[序列号 20, 序列号 10]
```

客户端校验第一张证书时，会查询它是否出现在 CRL 中。OpenSSL 为了方便查询，会把内存中的吊销记录排序：

```text
[序列号 10, 序列号 20]
```

记录内容相同，但排列顺序变了，重新编码得到的字节也会改变。原签名对应的是前一种编码。

之前的兼容代码调用了：

```cpp
i2d_re_X509_CRL_tbs(...)
```

这个函数会**强制重新编码** `TBSCertList`。当校验第二张证书时，内存中的记录已经排序，重新编码得到的便不再是 CA 当时签名的数据，于是再次报出 `CRL signature failure`。OpenSSL 文档明确说明，`i2d_re_*` 会强制重新编码并更新缓存。[OpenSSL 编码接口文档](https://docs.openssl.org/3.6/man3/i2d_re_X509_tbs/)

这也解释了为什么最初的空 CRL 测试能够通过。空列表没有顺序变化，无法触发这个缺陷。

**最终采取的修复**

1. 允许服务端证书 CN 包含空格，同时检查长度和不支持的字符。
2. 在签名校验失败且算法为 SM2-with-SM3 时，使用标准 ID 重新执行真正的密码学验签。
3. CRL 验签改用 `i2d_X509_CRL()` 保留的原始签名编码，再解析 ASN.1 结构，截取原始 `TBSCertList`，避免强制重新编码。
4. 将同一套处理接到证书申请模块和国密隧道 helper，覆盖申请后检查及实际连接时的检查。

最终的兼容验签实现在这里。[sm2CrlVerification.h](C:/Users/2004l/source/repos/caelispect/client/tlcp/sm2CrlVerification.h:13)

这项修复仍要求签名能够由 CA 公钥验证成功。证书链、有效期、吊销状态、用途和私钥匹配等检查继续执行。

**验证与证书落盘**

为了复现最后的问题，我专门构造了按 `20、10` 顺序存放吊销记录的 CRL，并连续验证签名证书和加密证书。旧代码失败，修复后通过。另外，将 CRL 签名篡改一个字节后，测试仍会正确拒绝。回归用例已加入工程。[tlcp_certificate_tests.cpp](C:/Users/2004l/source/repos/caelispect/tests/tlcp_certificate_tests.cpp:98)

之前 `pki` 中没有收到的证书，是因为安装流程在完整校验通过后才执行保存，校验失败会提前返回。现在这个错误消失后，流程才可以继续保存双证书、CA、CRL 和相关材料。[gmCertificateEnrollment.cpp](C:/Users/2004l/source/repos/caelispect/client/portal/gmCertificateEnrollment.cpp:373)

### 已签发的国密证书配置缺失或与控制中心不匹配
主要比较这两个值：

- **证书元数据中的地址**：服务程序目录下 `pki/enrollment.json` 的 `origin`
- **本次登录的控制中心地址**：客户端通过 IPC 传给服务的 `center`，取协议、主机和端口，例如 `https://192.168.1.144:8443`

旧代码还把几种情况合并成同一条报错，包括文件缺失、`serverName` 无效和隧道参数无效。

你这次实际是**服务找不到元数据文件**。客户端写在 `out/build/release/client/pki/enrollment.json`，服务读取的是 `C:\Program Files\Caelispect\pki/enrollment.json`，读取结果为空，因此触发报错。

用于防止切换控制中心后误用旧证书。但它只是检查本地 origin，无法证明证书可信，也不是建立国密隧道的必要条件。真正决定能否连接的是证书链、私钥匹配、有效期、CRL，以及服务端证书名称校验。

## 证书校验错误码日志中的 **OpenSSL X.509 证书校验错误码**
按工程当前依赖的头文件，范围为 `0–101`。

| 错误码 | 含义 |
|---:|---|
| 0 | 校验成功 |
| 1 | 未明确分类的校验错误 |
| 2 | 找不到签发者证书 |
| 3 | 找不到所需的 CRL |
| 4 | 无法解码或恢复证书签名 |
| 5 | 无法解码或恢复 CRL 签名 |
| 6 | 无法解析签发者公钥 |
| **7** | **证书签名验证失败** |
| **8** | **CRL 签名验证失败** |
| 9 | 证书尚未生效 |
| 10 | 证书已过期 |
| 11 | CRL 尚未生效 |
| 12 | CRL 已过期 |
| 13 | 证书 `notBefore` 时间字段格式错误 |
| 14 | 证书 `notAfter` 时间字段格式错误 |
| 15 | CRL `lastUpdate` 时间字段格式错误 |
| 16 | CRL `nextUpdate` 时间字段格式错误 |
| 17 | 内存不足 |
| 18 | 目标证书是未受信任的自签名证书 |
| 19 | 证书链中存在未受信任的自签名证书 |
| 20 | 无法从本地信任材料中找到签发者证书 |
| 21 | 无法验证目标证书签名，通常是证书链不完整 |
| 22 | 证书链过长 |
| 23 | 证书已被吊销 |
| 24 | 签发者公钥缺失 |
| 25 | 超过 CA 的证书路径长度限制 |
| 26 | 证书用途不符合当前验证要求 |
| 27 | 证书不受信任 |
| 28 | 证书被明确拒绝 |
| 29 | 候选签发者的 Subject 与证书 Issuer 不匹配 |
| 30 | Authority Key Identifier 与 Subject Key Identifier 不匹配 |
| 31 | Authority Key Identifier 中的签发者或序列号不匹配 |
| 32 | 签发者 Key Usage 没有允许签发证书 |
| 33 | 找不到 CRL 签发者 |
| 34 | 存在无法处理的证书关键扩展 |
| 35 | CRL 签发者 Key Usage 没有允许签署 CRL |
| 36 | 存在无法处理的 CRL 关键扩展 |
| 37 | 非 CA 证书的使用方式无效 |
| 38 | 超过代理证书路径长度限制 |
| 39 | Key Usage 没有允许数字签名 |
| 40 | 当前配置不允许代理证书 |
| 41 | 证书扩展无效 |
| 42 | 证书策略扩展无效 |
| 43 | 未满足显式证书策略要求 |
| 44 | CRL 的适用范围与证书不匹配 |
| 45 | 使用了不支持的扩展功能 |
| 46 | 资源范围未正确嵌套在上级证书授权范围内 |
| 47 | 名称违反允许范围约束 |
| 48 | 名称落入被排除的范围 |
| 49 | 名称子树约束的最小值或最大值不受支持 |
| 50 | 应用程序自定义验证失败 |
| 51 | 不支持的名称约束类型 |
| 52 | 不支持的名称约束语法 |
| 53 | 不支持的名称语法 |
| 54 | CRL 签发者证书路径验证失败 |
| 55 | 证书链存在循环 |
| 56 | Suite B 要求的证书版本不符合 |
| 57 | Suite B 不允许该公钥算法 |
| 58 | Suite B 不允许该椭圆曲线 |
| 59 | Suite B 不允许该签名算法 |
| 60 | Suite B 安全级别不符合要求 |
| 61 | Suite B 不允许使用 P-256 密钥签署 P-384 证书 |
| 62 | 主机名与证书不匹配 |
| 63 | 邮箱地址与证书不匹配 |
| 64 | IP 地址与证书不匹配 |
| 65 | 未匹配到有效的 DANE/TLSA 记录 |
| 66 | 终端证书公钥强度不足 |
| 67 | CA 公钥强度不足 |
| 68 | CA 签名摘要算法强度不足 |
| 69 | 校验 API 调用方式无效 |
| 70 | 证书存储查询失败 |
| 71 | 没有有效的证书透明度 SCT |
| 72 | 代理证书 Subject 名称违反要求 |
| 73 | 需要进行 OCSP 验证 |
| 74 | OCSP 验证失败 |
| 75 | OCSP 响应方不知道该证书的状态 |
| 76 | 不支持的签名算法 |
| 77 | 签名算法不匹配 |
| 78 | 证书内部与外部声明的签名算法不一致 |
| 79 | CA 证书无效 |
| 80 | 非 CA 证书设置了路径长度限制 |
| 81 | 设置了路径长度限制，但 Key Usage 未允许签发证书 |
| 82 | 非 CA 证书的 Key Usage 错误地允许签发证书 |
| 83 | Issuer 名称为空 |
| 84 | Subject 名称为空 |
| 85 | 缺少 Authority Key Identifier |
| 86 | 缺少 Subject Key Identifier |
| 87 | Subject Alternative Name 扩展为空 |
| 88 | Subject 为空，但 SAN 未标记为关键扩展 |
| 89 | CA 的 Basic Constraints 未标记为关键扩展 |
| 90 | Authority Key Identifier 被错误标记为关键扩展 |
| 91 | Subject Key Identifier 被错误标记为关键扩展 |
| 92 | CA 证书缺少 Key Usage |
| 93 | 包含扩展，但证书版本不是 X.509 v3 |
| 94 | EC 公钥使用了显式曲线参数 |
| 95 | 原始公钥 RPK 不受信任 |
| 96 | OCSP 响应无效 |
| 97 | OCSP 响应签名验证失败 |
| 98 | OCSP 响应尚未生效 |
| 99 | OCSP 响应已过期 |
| 100 | 没有收到 OCSP 响应 |
| 101 | CRL 验证失败的汇总错误 |

这些定义来自工程使用的 [x509_vfy.h](C:/Users/2004l/.conan2/p/b/opens1f47b84820d5a/p/include/openssl/x509_vfy.h)。其中部分错误只会在开启严格校验、特定策略或 OCSP 功能时出现。

## 多控制中心证书管理存储
对这个工程，我建议采用 **服务统一管理证书库，按控制中心、用户、设备隔离，每次更新生成独立版本**。这样能解决现在客户端与服务各读一个 `pki` 的问题，也方便以后切换多个控制中心。

直接复制当前 `pki` 会覆盖同名的 CA、私钥和证书，适合一次性迁移，长期使用应改成下面的组织方式。

(但是目前是 client 管理证书
- client 发送设备 ID 和版本号，本机 service 推导完整路径，再通过 --pki 传给 helper
- 需要解决
client 与服务读取不同目录: 传递路径参数
更新时 helper 正在使用旧版本:	先完成新版本校验，协调停止旧隧道，再切换和删除旧版本
高权限服务读取用户可写文件:	服务限制可读取的目录，校验证书、私钥匹配关系及文件路径，避免加载任意文件)

### 1. 统一存储位置

Windows 正式安装建议使用：

```text
C:\ProgramData\Caelispect\pki\
```

由服务统一读写。客户端向服务请求生成 CSR、安装签发结果、启动指定证书配置。`ProgramData` 适合应用数据，目录权限需要单独设置，避免普通用户修改其他人的证书。微软也区分了它与程序安装目录的用途。[ProgramData 文档](https://learn.microsoft.com/en-us/windows-hardware/customize/desktop/unattend/microsoft-windows-shell-setup-folderlocations-programdata)

如果继续要求放在程序目录下，也可以使用 `C:\Program Files\Caelispect\pki`，但客户端和服务必须共享这个确定的路径，后续写入由服务负责。

### 2. 目录按身份隔离

推荐结构如下：

```text
pki/
  centers/
    <centerId>/
      center.json
      trust/
        <caFingerprint>/
          ca.crt
      identities/
        <identityId>/
          current.json
          generations/
            <generationId>/
              client_sign.key
              client_enc.key
              client_sign.csr
              client_enc.csr
              client_sign.crt
              client_enc.crt
              ca.crl
              enrollment.json
```

各标识的含义：

| 标识 | 建议来源 |
|---|---|
| `centerId` | 规范化的控制中心 HTTPS origin 的 SHA-256 |
| `identityId` | 该中心下用户 ID、设备 ID，以及本机 Windows 用户 SID 的组合哈希 |
| `generationId` | 本地生成的随机 ID |
| `caFingerprint` | CA 证书 DER 的 SHA-256 |

例如 `https://vpn.example.com` 与 `https://vpn.example.com:443` 应得到相同 `centerId`。不同端口默认视为不同中心。

**不要用 `gmHost`、`serverName` 或用户名作为目录身份。** 网关地址和服务端证书名称可能变化，用户名也可能重名或被修改。若控制中心以后提供稳定的中心 UUID，可以在可信绑定后支持地址迁移。

### 3. 私钥由服务生成并保管

适合现有 helper 架构的流程是：

1. 客户端完成登录，向服务申请该身份的两份 CSR。
2. 服务生成或复用两把不同的 SM2 私钥，只返回 CSR。
3. 客户端携带 token 调用签发接口。
4. 服务接收公开证书材料，校验后保存，并返回一个不包含路径的配置 ID。
5. 建立隧道时，服务根据配置 ID 选择材料并启动 helper。

私钥权限只授予服务账户和管理员。客户端通过 IPC 获取状态，不能指定任意私钥路径。Windows 文件权限应在创建目录和文件时设置。[文件安全与访问权限](https://learn.microsoft.com/en-us/windows/win32/fileio/file-security-and-access-rights)

当前 helper 要读取 PEM 私钥，因此第一阶段采用受保护目录和 ACL 最容易落地。以后若要接 Windows 密钥存储或硬件密钥，需要同时改造 helper 的密钥加载方式。

### 4. 更新必须整套切换

当前逐个覆盖文件可能在中途失败后留下“新证书配旧私钥”的状态。建议改成：

- 新材料写入新的 `generationId` 目录。
- 校验双证书、密钥匹配、设备身份、用途、有效期、CA 和 CRL。
- 全部成功后，原子更新 `current.json`。
- 正在运行的 helper 固定使用启动时选定的版本目录。

证书更新可能已经吊销旧证书，因此**不能把旧版本当成一定可用的回退方案**。它主要用于仍在运行的连接和故障排查，后续重新连接必须检查最新 CRL。

### 5. 缓存、效率与清理

这类证书库通常无需数据库，目录加少量 JSON 就够用：

- 同一身份复用私钥和 CSR，避免每次登录都换钥、触发旧证书吊销。
- 证书剩余有效期超过一天且 CRL 新鲜时，直接使用缓存。
- CRL 在 `nextUpdate` 前刷新；断开期间无需定时请求，下次连接前检查。
- 同一身份的申请、刷新和版本切换加锁，避免并发签发。
- 保留当前版本和仍被 helper 使用的版本，过时私钥及时清理。
- CA 链可按指纹共享。CRL 初期按签发版本保存，后续确有需要再做去重。

不同中心的 CA 应独立维护。同一中心返回不同 CA 时，应进入明确的信任更新流程，不能自动覆盖已有信任。

对于你现在的情况，旧证书可以先作为独立配置保留，新签发的证书归入 `192.168.1.144:8443` 对应的中心目录。后续切换控制中心只切换配置 ID，就不会再发生整套 `pki` 相互覆盖。


## 如何判断不需要请求证书
当前通过 `cachedLifetime()` 判断能否复用程序目录 `pki` 中的材料。**以下检查全部通过，才跳过证书申请接口。**

1. **本地材料有效**
   - 签名证书、加密证书、两把私钥、CA 和 CRL 均能读取、解析。
   - 两把私钥不同，且分别匹配对应证书。
   - 证书 CN 匹配当前设备 ID，两张证书的 Subject 相同。
   - SM2/SM3 算法、签名/加密用途和 `clientAuth` 用途正确。
   - 证书链和 CRL 验签通过，证书未被吊销。

2. **剩余时间充足**
   - 两张证书的剩余有效期均 **超过 24 小时**。
   - CRL 的有效剩余时间 **超过 5 分钟**，计算为：
     ```text
     min(nextUpdate − 当前时间, lastUpdate + 24小时 − 当前时间)
     ```
    cachedLifetime会调用 lifetime()，再通过 validLeaf() 分别检查签名证书和加密证书。
    两张证书的 Subject CN 都必须与当前 deviceId 完全一致


    
3. **如果存在 `enrollment.json`，身份必须匹配**
   - 控制中心 origin、设备 ID、账号哈希与当前登录一致。
   - 两张证书的文件指纹与记录一致。
   - `serverName` 有效。

### 手动把gateway.lab放到客户端pik目录下
    触发证书请求接口，因为其中的CRL nextupdate 是2026-11-27， lastUpdate+24小时 是 2026-10-29
    cachedLifetime 会取更小的那个
    因为这份 CRL 的 lastUpdate 是 2026-10-28，客户端最多只使用到 10月29日。现在已是11月20日，所以客户端要求刷新
    
    修改cachedLifetime， 直接返回一天的时间,这函数返回的是距离下次刷新的毫秒数，定时器到时会调用prepareGmCertificates(true)，直接请求证书接口
    
    m_gmCertificateRenewalTimer
它用于安排下一次证书续期或 CRL 刷新。触发时间取以下两者中较早的一个：
- 双证书到期前 1 天。
- CRL 刷新截止前 5 分钟。当前代码将截止时间限制为 nextUpdate 与 lastUpdate + 24小时 中较早的时间。

### CRL刷新
持续连接时，大约每 23 小时 55 分钟会调用一次同一个签发接口，主要为了获取新的 CRL。
(因为服务端约定CRL 的 24 小时有效期，减去提前刷新的 5 分钟)
但调用接口不一定会重新签发证书。按服务端约定：
- 复用同一对 CSR，证书剩余有效期超过一天时，返回原证书。
- 每次请求都会更新 CRL。
- 临近到期或更换密钥时，才签发新证书。
因此通常是每天刷新 CRL，同时取回原来的双证书。当前客户端会把返回材料保存为新本地版本、删除旧版本，并重启国密隧道使用新材料。

未运行或已退出登录时，不会在后台每天请求；下次连接前会重新检查


有一个当前实现的特殊行为：**没有 `enrollment.json` 时，仍允许预置证书通过上述证书检查后复用**，此时无法通过元数据核对控制中心和账号归属。

另外，Debug 中 `doNotRequestCert = true` 会直接跳过申请；正常默认值是 `false`。连接期间刷新定时器触发后，会请求接口更新材料。


## 服务端crl 过期检测
我先复现你的命令：

```bash
runuser -u hvpn -- /usr/local/bin/hvpn-server \
  --check-config /etc/hvpn/server.conf
```

确认仍报 `certificates_invalid / 1005`，然后做了以下只读检查：

1. 从配置中读取 CA、CRL、双证书和私钥的路径，用 `test -r` 检查 `hvpn` 用户是否能读取，**没有读取私钥内容**。
2. 用 `ldd /usr/local/bin/hvpn-server` 确认实际加载的是 `/usr/local/tongsuo/lib64` 下的铜锁。
3. 用铜锁查看证书有效期和 CRL 更新时间：

```bash
export LD_LIBRARY_PATH=/usr/local/tongsuo/lib64

/usr/local/tongsuo/bin/openssl crl \
  -in /etc/hvpn/pki/ca.crl \
  -noout -issuer -lastupdate -nextupdate

/usr/local/tongsuo/bin/openssl x509 \
  -in /etc/hvpn/pki/server_sign.crt \
  -noout -subject -issuer -dates
```

加密证书和 CA 也分别执行了相同检查。

最后，以 **`hvpn` 用户身份**执行实际证书链及吊销校验：

```bash
runuser -u hvpn -- env LD_LIBRARY_PATH=/usr/local/tongsuo/lib64 \
  /usr/local/tongsuo/bin/openssl verify \
  -CAfile /etc/hvpn/pki/ca.crt \
  -CRLfile /etc/hvpn/pki/ca.crl \
  -crl_check -purpose sslserver \
  /etc/hvpn/pki/server_sign.crt \
  /etc/hvpn/pki/server_enc.crt
```

这一步明确返回 **`error 12: CRL has expired`**，结合 `date -u` 和 CRL 的 `nextUpdate`，确认了过期原因。所有命令均未修改配置或证书文件。

## 本地证书测试,不用控制中心的
generate-test-pki.sh 修改CN为deviceId, CN 都必须与当前设备 ID 完全一致
bool validLeaf(X509 *cert, EVP_PKEY *key, const QByteArray &device, bool signing)
{
    if (!cert || !key || X509_get_signature_nid(cert) != NID_SM2_with_SM3
            || X509_check_ca(cert) != 0 || X509_check_private_key(cert, key) != 1
            || !matchesDevice(X509_get_subject_name(cert), device)) return false;
    const auto ku = X509_get_key_usage(cert);
    const auto eku = X509_get_extended_key_usage(cert);
    return ku != UINT32_MAX && eku != UINT32_MAX && (eku & XKU_SSL_CLIENT)
            && (signing ? (ku & KU_DIGITAL_SIGNATURE) && !(ku & (KU_KEY_ENCIPHERMENT | KU_DATA_ENCIPHERMENT | KU_KEY_AGREEMENT))
                        : (ku & KU_KEY_ENCIPHERMENT) && !(ku & KU_DIGITAL_SIGNATURE));
}

Debug 模式。开启 doNotRequestCert 时，客户端会从 %LOCALAPPDATA%\Caelispect\pki 读取当前控制中心和设备的 current.json

generate-test-pki.sh在服务端执行后生成目录pki-lab
把pki-lab/client发给客户端
更新enrollment.json 的 signFingerprint 和 encFingerprint,确认它们分别与当前两张证书文件的 SHA‑256 一致


**固定的是证书库根目录 %LOCALAPPDATA%，`--pki` 传的是本次连接选中的证书版本目录。** 这是当前实现里的两层约定。

Windows 本地服务按客户端所属用户定位 `%LOCALAPPDATA%\Caelispect\pki`。客户端通过 IPC 只传设备 ID 和证书版本，服务结合控制中心地址算出 `centers\...\versions\...` 的完整路径，再通过 `--pki` 交给隧道 helper。这样，即使 helper 由特权服务启动，也会读取登录用户选中的那套证书。[服务定位证书库](C:/Users/2004l/source/repos/caelispect/service/server/gmTunnelService.cpp:181) · [服务选择版本并传参](C:/Users/2004l/source/repos/caelispect/client/portal/gmTunnelProcess.cpp:117)

所以，**客户端无需传证书路径给服务**已经实现。服务启动 helper 时，仍需要告诉它这次用哪个目录。
## pki-diag
保存内容：签名证书、加密证书、CA 链、CRL，以及校验阶段、错误码和校验时的 UTC 时间。私钥、登录 token 和完整接口响应不落盘。
隔离方式：隧道只从正式的 pki 读取证书。诊断样本不参与连接，也不更新 current.json。
保留策略：先只保留最近一次失败，避免反复重试堆积文件。诊断写入失败时，仍显示原来的校验错误。

## check script
1. 服务端[check-server-pki.sh]

```bash
sudo bash check-server-pki.sh --pki-dir /etc/hvpn/pki
```

检查证书/CRL 格式、有效期、签发链、吊销状态、SM2/SM3、证书用途、私钥配对和 `hvpn` 读取权限。**只读检查，不修改证书或重启服务，也不输出私钥内容。**

可指定铜锁路径：

```bash
sudo bash check-server-pki.sh \
  --openssl /usr/local/tongsuo/bin/openssl
```

输出 `[OK]`、`[WARN]`、`[FAIL]`；有失败时退出码为 `1`。已通过临时 SM2 证书测试，包括错配、过期、吊销等异常场景，尚未检查你服务器上的实际证书。

2. 客户端 deploy/Test-GmCertificate.ps1
## 国密证书和https证书检查步骤
/api/gateway/gm-certificates/authorize
verify_control_center_ca_file=true 会导致国密服务端请求控制中心cert时失败：curl_code=60，HTTP 未完成 (gm-certificates/authorize] http_status=0 curl_code=60)
故障原因是控制中心 8443 的 HTTPS 证书与访问 IP 不匹配 查的步骤是啥
当时按以下顺序查的，全程只读。

**1. 检查国密证书的有效期和签发者**

SSH 登录后执行：

```bash
for f in /etc/hvpn/pki/*.crt; do
  echo "$f"
  openssl x509 -in "$f" -noout -subject -issuer -dates
done

openssl crl -in /etc/hvpn/pki/ca.crl \
  -noout -issuer -lastupdate -nextupdate
```

结果是两张服务端证书、CA 和 CRL 都在有效期内。随后验签也通过：

```bash
openssl verify \
  -vfyopt distid:1234567812345678 \
  -CAfile /etc/hvpn/pki/ca.crt \
  /etc/hvpn/pki/server_sign.crt \
  /etc/hvpn/pki/server_enc.crt
```

**2. 查看设备授权失败日志**

```bash
journalctl -u hvpn --since "3 hours ago" --no-pager -o cat \
  | grep -Ei 'authorize|control_center_http|authentication_failed'
```

日志提供了最关键的信息：

```text
origin: https://192.168.1.144:8443
path: /api/gateway/gm-certificates/authorize
trust: configured_ca
curl_code: 60
http_status: 0
```

这说明网关访问控制中心时，HTTPS 证书校验失败，请求还没得到 HTTP 响应。

**3. 查看 8443 实际出示的证书**

```bash
openssl s_client \
  -connect 192.168.1.144:8443 \
  -showcerts </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

它的 SAN 是：

```text
DNS:localhost
DNS:*.vpn.local
IP Address:127.0.0.1
```

其中没有 `192.168.1.144`。

**4. 使用网关配置的 CA，直接验证访问 IP**

```bash
openssl s_client \
  -connect 192.168.1.144:8443 \
  -CAfile /etc/hvpn/control-center-ca.crt \
  -verify_return_error \
  -verify_ip 192.168.1.144 </dev/null
```

返回：

```text
verify error:num=64:IP address mismatch
Verify return code: 64 (IP address mismatch)
```

再用同一 CA 验证回环地址：

```bash
openssl s_client \
  -connect 127.0.0.1:8443 \
  -CAfile /etc/hvpn/control-center-ca.crt \
  -verify_return_error \
  -verify_ip 127.0.0.1 </dev/null
```

返回：

```text
Verification: OK
Verify return code: 0 (ok)
```

**结论来自日志与实测的对应关系**：设备授权实际访问 `.144:8443`，证书没有这个 IP，直接验证也明确返回 IP 不匹配。另外发现配置文件写的是 `127.0.0.1:8443`，但日志中的实际请求用了 `.144:8443`，这个地址选择逻辑当时尚未继续追查。
