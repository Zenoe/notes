开发阶段完全没必要每次打 `.run`，最简单是“增量编译 + 替换两个二进制 + 重启服务”。

当前安装位置是：

- 客户端：`/opt/Caelispect/bin/Caelispect`
- 服务：`/opt/Caelispect/bin/Caelispect-service`
- systemd 服务名：`Caelispect`

### 推荐方案：增量替换

假设 Linux 构建目录为 `out/build/release`：

```bash
REPO=/你的路径/caelispect
BUILD="$REPO/out/build/release"

ninja -C "$BUILD" Caelispect Caelispect-service

sudo systemctl stop Caelispect
sudo install -m 0755 \
  "$BUILD/service/server/Caelispect-service" \
  /opt/Caelispect/bin/Caelispect-service

sudo install -m 0755 \
  "$BUILD/client/Caelispect" \
  /opt/Caelispect/bin/Caelispect

sudo systemctl start Caelispect
```

关闭旧客户端后重新启动：

```bash
/opt/Caelispect/bin/Caelispect
```

这次修复同时修改了：

- [localsocketcontroller.cpp](C:/Users/2004l/source/repos/caelispect/client/mozilla/localsocketcontroller.cpp)：属于客户端
- [iputilslinux.cpp](C:/Users/2004l/source/repos/caelispect/client/platforms/linux/daemon/iputilslinux.cpp)：属于后台服务

所以这一次两个二进制都要替换。

### 更省事：服务直接指向构建目录

开发机可以执行：

```bash
sudo systemctl edit Caelispect
```

写入：

```ini
[Service]
ExecStart=
ExecStart=/你的绝对路径/caelispect/out/build/release/service/server/Caelispect-service
```

然后：

```bash
sudo systemctl daemon-reload
sudo systemctl restart Caelispect
```

客户端也直接运行构建产物：

```bash
./out/build/release/client/Caelispect
```

以后修改代码只需：

```bash
ninja -C out/build/release Caelispect Caelispect-service
sudo systemctl restart Caelispect
./out/build/release/client/Caelispect
```

只有修改以下内容时才需要重新打 `.run`：

- 安装脚本或 systemd unit
- 新增/删除动态库
- Qt、Conan 等依赖发生变化
- 安装目录结构发生变化
- 准备正式发布包

systemd 当前确实固定运行 `/opt/Caelispect/bin/Caelispect-service`，见 [Caelispect.service](C:/Users/2004l/source/repos/caelispect/deploy/data/linux/Caelispect.service:10)。


ls deploy/build/
3rd                             client          CMakeFiles           conan               CPackConfig.cmake  CPackSourceConfig.cmake          Makefile
Caelispect_1.0.1_linux_x64.run  CMakeCache.txt  cmake_install.cmake  conan_host_profile  _CPack_Packages    install_manifest_Caelispect.txt  service
没有release

你的实际构建目录就是 `deploy/build`，而且使用的是 Makefiles，不需要 `release` 子目录。

直接这样增量编译：

```bash
make -C deploy/build -j"$(nproc)" Caelispect Caelispect-service
```

构建产物通常位于：

```text
deploy/build/client/Caelispect
deploy/build/service/server/Caelispect-service
```

确认一下：

```bash
ls -l deploy/build/client/Caelispect
ls -l deploy/build/service/server/Caelispect-service
```

然后关闭客户端，增量替换：

```bash
sudo systemctl stop Caelispect

sudo install -m 0755 \
  deploy/build/service/server/Caelispect-service \
  /opt/Caelispect/bin/Caelispect-service

sudo install -m 0755 \
  deploy/build/client/Caelispect \
  /opt/Caelispect/bin/Caelispect

sudo systemctl start Caelispect
/opt/Caelispect/bin/Caelispect
```

以后可以写成 `dev-install.sh`：

```bash
#!/bin/bash
set -euo pipefail

BUILD_DIR="$(pwd)/deploy/build"
INSTALL_DIR="/opt/Caelispect/bin"

make -C "$BUILD_DIR" -j"$(nproc)" Caelispect Caelispect-service

sudo systemctl stop Caelispect
sudo install -m 0755 \
  "$BUILD_DIR/service/server/Caelispect-service" \
  "$INSTALL_DIR/Caelispect-service"
sudo install -m 0755 \
  "$BUILD_DIR/client/Caelispect" \
  "$INSTALL_DIR/Caelispect"
sudo systemctl start Caelispect

echo "Caelispect development binaries installed."
```

使用：

```bash
chmod +x dev-install.sh
./dev-install.sh
```

这样只增量编译变化的 `.cpp`，不再生成和运行 `Caelispect_1.0.1_linux_x64.run`。
