**在一台 Ubuntu 上模拟客户端、VPN 网关、公司内网三台机器，先验证 IP、路由和访问链路。**

这一阶段没有加密、没有 TLCP、没有 UDP 隧道程序，不会修改真实公网网卡。

## 1. 拓扑

```mermaid
flowchart LR
    C["vpn-client<br/>10.2.0.2"]
    G["vpn-gateway<br/>10.2.0.1"]
    L["corp-lan<br/>10.10.0.20:443"]

    C <-->|模拟VPN接口| G
    G <-->|企业内网接口| L
```

对应网络：

```text
客户端模拟 VPN 接口：10.2.0.2/24
网关模拟 VPN 接口：  10.2.0.1/24

网关企业内网接口：   10.10.0.1/24
公司服务：           10.10.0.20/24
```

## 2. 创建三个网络命名空间

在 Ubuntu 上执行：

```bash
sudo -i

ip netns add vpn-client
ip netns add vpn-gateway
ip netns add corp-lan

ip netns list
```

应该看到：

```text
corp-lan
vpn-gateway
vpn-client
```

启动各命名空间的 loopback：

```bash
ip netns exec vpn-client ip link set lo up
ip netns exec vpn-gateway ip link set lo up
ip netns exec corp-lan ip link set lo up
```

## 3. 创建“客户端—网关”模拟 VPN 网卡

这里使用 veth 模拟未来的 TUN 链路：

```bash
ip link add vpn-client0 type veth peer name vpn-gateway0

ip link set vpn-client0 netns vpn-client
ip link set vpn-gateway0 netns vpn-gateway
```

配置客户端一侧：

```bash
ip netns exec vpn-client ip link set vpn-client0 name vpn0
ip netns exec vpn-client ip link set vpn0 up
ip netns exec vpn-client ip addr add 10.2.0.2/24 dev vpn0
```

配置网关一侧：

```bash
ip netns exec vpn-gateway ip link set vpn-gateway0 name vpn0
ip netns exec vpn-gateway ip link set vpn0 up
ip netns exec vpn-gateway ip addr add 10.2.0.1/24 dev vpn0
```

检查地址：

```bash
ip netns exec vpn-client ip addr show vpn0
ip netns exec vpn-gateway ip addr show vpn0
```

测试客户端能否访问网关：

```bash
ip netns exec vpn-client ping -c 3 10.2.0.1
```

预期：

```text
3 packets transmitted, 3 received, 0% packet loss
```

这一步只证明：

```text
客户端 10.2.0.2
    ↔
网关 10.2.0.1
```

## 4. 创建“网关—公司内网”模拟网卡

创建第二条 veth：

```bash
ip link add gateway-corp0 type veth peer name corp-gateway0

ip link set gateway-corp0 netns vpn-gateway
ip link set corp-gateway0 netns corp-lan
```

配置网关企业内网侧：

```bash
ip netns exec vpn-gateway ip link set gateway-corp0 name corp0
ip netns exec vpn-gateway ip link set corp0 up
ip netns exec vpn-gateway ip addr add 10.10.0.1/24 dev corp0
```

配置公司内网服务侧：

```bash
ip netns exec corp-lan ip link set corp-gateway0 name lan0
ip netns exec corp-lan ip link set lan0 up
ip netns exec corp-lan ip addr add 10.10.0.20/24 dev lan0
```

设置公司服务的默认路由：

```bash
ip netns exec corp-lan ip route add default via 10.10.0.1
```

测试网关能否访问公司服务：

```bash
ip netns exec vpn-gateway ping -c 3 10.10.0.20
```

此时链路是：

```text
网关 10.10.0.1
    →
公司服务 10.10.0.20
```

## 5. 打开网关转发

Linux 默认不会自动把一个接口收到的包转发到另一个接口。

执行：

```bash
ip netns exec vpn-gateway sysctl -w net.ipv4.ip_forward=1
```

检查：

```bash
ip netns exec vpn-gateway sysctl net.ipv4.ip_forward
```

预期：

```text
net.ipv4.ip_forward = 1
```

## 6. 给客户端增加公司内网路由

在客户端命名空间中执行：

```bash
ip netns exec vpn-client ip route add 10.10.0.0/16 via 10.2.0.1 dev vpn0
```

查看：

```bash
ip netns exec vpn-client ip route
```

应该看到类似：

```text
10.2.0.0/24 dev vpn0 proto kernel scope link src 10.2.0.2
10.10.0.0/16 via 10.2.0.1 dev vpn0
```

现在客户端访问 `10.10.0.20` 时，会把包交给 `10.2.0.1`。

## 7. 设置网关防火墙转发规则

如果 Ubuntu 默认防火墙策略阻止转发，可以在网关命名空间中执行：

```bash
ip netns exec vpn-gateway iptables -A FORWARD \
    -i vpn0 -o corp0 \
    -s 10.2.0.0/24 -d 10.10.0.0/16 \
    -j ACCEPT

ip netns exec vpn-gateway iptables -A FORWARD \
    -i corp0 -o vpn0 \
    -s 10.10.0.0/16 -d 10.2.0.0/24 \
    -j ACCEPT
```

## 8. 从客户端访问公司服务

先测试 ICMP：

```bash
ip netns exec vpn-client ping -c 3 10.10.0.20
```

预期：

```text
10.10.0.20 ping statistics
3 packets transmitted, 3 received, 0% packet loss
```

再在公司内网命名空间启动一个 HTTP 服务。

先开一个终端：

```bash
sudo -i
ip netns exec corp-lan python3 -m http.server 443 --bind 10.10.0.20
```

另开一个终端，从客户端访问：

```bash
ip netns exec vpn-client curl http://10.10.0.20:443
```

如果成功，会返回 Python HTTP 服务的目录页面。

注意这里使用的是：

```text
http://10.10.0.20:443
```

虽然端口号是 443，但当前只是普通 HTTP，不是真正 HTTPS。这样可以避免证书干扰，把重点放在网络连通性上。

## 9. 抓包观察

观察客户端模拟 VPN 接口：

```bash
ip netns exec vpn-client tcpdump -ni vpn0
```

观察网关企业内网接口：

```bash
ip netns exec vpn-gateway tcpdump -ni corp0
```

再次执行：

```bash
ip netns exec vpn-client curl http://10.10.0.20:443
```

你应该看到：

```text
客户端 vpn0：
10.2.0.2 → 10.10.0.20

网关 corp0：
10.2.0.2 → 10.10.0.20
```

这一步非常重要，它说明网关只是转发 IP 包，当前还没有真正的隧道封装。

## 10. 阶段 0 的验收标准

全部满足即可进入阶段 1：

```text
[ ] vpn-client 能 ping 10.2.0.1
[ ] vpn-gateway 能 ping 10.10.0.20
[ ] vpn-client 能 ping 10.10.0.20
[ ] vpn-client 能 curl http://10.10.0.20:443
[ ] tcpdump 能看到客户端到公司服务的 IP 包
[ ] 能解释 10.2.0.2、10.2.0.1、10.10.0.20 的作用
[ ] 能解释客户端路由为什么指向 10.2.0.1
```

## 11. 清理实验环境

停止 Python HTTP 服务后，执行：

```bash
ip netns del vpn-client
ip netns del vpn-gateway
ip netns del corp-lan
```

检查是否清理干净：

```bash
ip netns list
```

如果没有输出，说明实验环境已删除。

## 12. 阶段 0 你应该理解的核心概念

这一阶段重点不是记命令，而是理解：

```text
10.2.0.2
```

是客户端在 VPN 网络中的虚拟地址。

```text
10.2.0.1
```

是 VPN 网关在 VPN 网络中的虚拟地址。

```text
10.10.0.20
```

是公司内网真实服务地址。

客户端访问公司服务时：

```text
应用：
10.2.0.2:随机端口
    →
10.10.0.20:443

客户端路由：
10.10.0.0/16
    →
10.2.0.1

网关：
收到 VPN侧数据
    →
转发到企业内网侧
```

阶段 1 会把这条已经验证过的路径改成：

```text
客户端应用
→ 客户端真正 TUN
→ UDP封装
→ VPN网关程序
→ 网关真正 TUN
→ 公司内网
```

也就是说，阶段 0 中的 `veth vpn0` 是为了帮助理解和验证网络；阶段 1 才开始编写真正的客户端和服务端程序。



* ip link
ip netns exec vpn-client ip link set lo up
-- activates the local loopback (lo) network interface inside an isolated network namespace named vpn-client

When a new network namespace is created in Linux, it starts completely empty. Although it automatically receives its own isolated loopback interface (lo), that interface defaults to a DOWN

Without bringing the loopback interface up, any application or network service executed inside the vpn-client namespace that relies on local inter-process communication (like connecting to localhost or 127.0.0.1) will immediately fail. Activating it is usually the very first step after creating a namespace.

** veth pair（Virtual Ethernet pair，虚拟以太网对）
Linux 内核中的一种虚拟网络设备。你可以把它想象成一条虚拟的网线。这条“网线”非常特殊，它有且仅有两个端点（接口）。从其中一个接口发送的任何数据包，都会无缝地、直接地从另一个接口接收到。

## routes
➜  ~ ip netns exec corp-lan ip route
default via 10.10.0.1 dev lan0
10.10.0.0/24 dev lan0 proto kernel scope link src 10.10.0.20
➜  ~ ip netns exec vpn-client ip route
10.2.0.0/24 dev vpn0 proto kernel scope link src 10.2.0.2
10.10.0.0/16 via 10.2.0.1 dev vpn0
➜  ~ ip netns exec vpn-gateway ip route
10.2.0.0/24 dev vpn0 proto kernel scope link src 10.2.0.1
10.10.0.0/24 dev corp0 proto kernel scope link src 10.10.0.1
➜  ~ ip netns exec corp-lan ip route
default via 10.10.0.1 dev lan0
10.10.0.0/24 dev lan0 proto kernel scope link src 10.10.0.20
➜  ~ ip netns exec vpn-client ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
26: vpn0@if25: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether f2:95:1e:04:96:ca brd ff:ff:ff:ff:ff:ff link-netns vpn-gateway
    inet 10.2.0.2/24 scope global vpn0
       valid_lft forever preferred_lft forever
    inet6 fe80::f095:1eff:fe04:96ca/64 scope link
       valid_lft forever preferred_lft forever
➜  ~ ip netns exec vpn-gateway ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
25: vpn0@if26: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether ca:55:64:bb:01:ed brd ff:ff:ff:ff:ff:ff link-netns vpn-client
    inet 10.2.0.1/24 scope global vpn0
       valid_lft forever preferred_lft forever
    inet6 fe80::c855:64ff:febb:1ed/64 scope link
       valid_lft forever preferred_lft forever
30: corp0@if29: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 16:66:9f:c8:46:49 brd ff:ff:ff:ff:ff:ff link-netns corp-lan
    inet 10.10.0.1/24 scope global corp0
       valid_lft forever preferred_lft forever
    inet6 fe80::1466:9fff:fec8:4649/64 scope link
       valid_lft forever preferred_lft forever
➜  ~ ip netns exec corp-lan ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
29: lan0@if30: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 6e:14:69:97:a4:dc brd ff:ff:ff:ff:ff:ff link-netns vpn-gateway
    inet 10.10.0.20/24 scope global lan0
       valid_lft forever preferred_lft forever
    inet6 fe80::6c14:69ff:fe97:a4dc/64 scope link
       valid_lft forever preferred_lft forever
