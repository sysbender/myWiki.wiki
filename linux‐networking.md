下面是一份可直接用于内部培训、技术分享或自学的 Linux 网络培训材料。我会把你提供的内容重新组织成“概念 → 数据包路径 → 命令 → 实验 → 思考题”的学习路径，并把 TAP/TUN、veth、Bridge、VLAN 和 Network Namespace 串起来。

Linux 虚拟网络与网络命名空间培训材料
1. 培训目标

完成本培训后，学员应该能够：

理解 Linux 网络协议栈的基本工作方式。
区分二层、三层网络设备。
理解 TAP、TUN、veth、Bridge、VLAN 的作用和区别。
使用 ip、bridge、tcpdump 等工具观察 Linux 网络。
创建和管理 Network Namespace。
使用 veth pair 连接两个 Network Namespace。
使用 Linux Bridge 模拟交换机。
使用 VLAN 对二层网络进行逻辑隔离。
理解容器网络的基本实现原理。
能够根据数据包路径判断：一个数据包究竟经过了哪些 Linux 网络设备和协议栈组件。
2. Linux 网络学习的核心思维方式

学习 Linux 网络时，最容易陷入的问题是：

“我记住了很多命令，但是不知道这些命令到底改变了什么。”

因此，本课程不建议单纯背命令，而应该始终回答三个问题：

这个网络设备工作在哪一层？
数据包从哪里来，要到哪里去？
中间经过了哪些设备和协议栈？

例如：

Namespace A
    |
  veth-a
    |
  veth-b
    |
Namespace B


这里 veth-a 和 veth-b 是一对虚拟网卡。

如果 Namespace A 中的数据从 veth-a 发出，那么 Linux 会自动把数据交给 veth-b。

再例如：

       veth
        |
        v
     Linux Bridge
      /       \
   veth       eth0
    |           |
Namespace       外部网络


这里 Bridge 的作用就类似物理交换机。

3. Linux 网络设备的层次

理解下面这张图非常重要：

                    用户程序
                       |
                       |
                 Socket API
                       |
              +--------+--------+
              | Linux TCP/IP    |
              | Protocol Stack  |
              +--------+--------+
                       |
                 IP / Routing
                       |
              +--------+--------+
              |    Link Layer   |
              +--------+--------+
                       |
       +---------------+----------------+
       |               |                |
      eth0            tap0            bridge
       |               |                |
       |             用户程序            |
       |                                |
       +---------- Physical NIC --------+


可以粗略地理解：

设备	主要层次	核心作用
TUN	L3	给用户程序提供虚拟 IP 网络设备
TAP	L2	给用户程序提供虚拟 Ethernet 设备
veth	L2	两端互相连接的虚拟网卡
Bridge	L2	软件交换机
VLAN	L2	对二层网络进行逻辑隔离
eth0	L2/L3	真实物理/虚拟网卡

需要注意：

“工作在二层/三层”并不意味着设备永远只能处理这一层的数据。

Linux 网络设备最终如何参与协议栈，还与 IP 地址、路由、Bridge、Namespace 等配置有关。

4. Network Namespace：理解 Linux 虚拟网络的基础

在学习 veth、Bridge、TAP/TUN 之前，建议先理解 Network Namespace。

Network Namespace 可以理解为：

Linux 内核中一个独立的网络环境。

不同 Namespace 可以拥有独立的：

Network Interface
IP 地址
Routing Table
ARP/Neighbor Table
iptables/nftables 规则
Socket
网络设备

例如：

                    Linux Host

       +-------------------------------+
       |                               |
       |  Namespace A    Namespace B   |
       |                               |
       |    eth0            eth0       |
       |      |              |         |
       |      +------ ? -----+         |
       |                               |
       +-------------------------------+


Namespace A 和 Namespace B 默认是相互隔离的。

可以把它们理解成：

Namespace A ≈ 一台虚拟主机
Namespace B ≈ 另一台虚拟主机


这也是为什么 Network Namespace 非常适合学习容器网络。

5. 创建 Network Namespace

创建两个 Namespace：

sudo ip netns add ns1
sudo ip netns add ns2


查看：

ip netns list


进入 Namespace 执行命令：

sudo ip netns exec ns1 ip addr


例如：

sudo ip netns exec ns1 ip link


删除：

sudo ip netns del ns1
sudo ip netns del ns2

6. TAP/TUN
6.1 TAP/TUN 是什么？

TAP/TUN 是 Linux 提供给用户态程序使用的虚拟网络设备。

内核通过：

/dev/net/tun


向用户态程序提供接口。

可以把它理解成一条管道：

Linux Kernel Network Stack
          |
          |
      /dev/net/tun
          |
          |
     User Program


用户程序可以通过这个设备：

向 Linux 网络协议栈注入数据；
从 Linux 网络协议栈接收数据。
7. TAP 和 TUN 的区别

最重要的区别：

TAP = Layer 2
TUN = Layer 3

TAP

TAP 模拟 Ethernet 网卡。

数据内容是 Ethernet Frame：

+--------+--------+------+----------------+
| Dst MAC| Src MAC| Type | Payload        |
+--------+--------+------+----------------+


因此 TAP 可以看到：

Destination MAC
Source MAC
EtherType
IP Packet

例如：

VM
 |
TAP
 |
Bridge
 |
eth0


这种结构非常适合虚拟机网络。

7.1 TUN

TUN 工作在三层。

它处理的是 IP Packet：

+----------+----------------+
| IP Header| Payload        |
+----------+----------------+


不会提供 Ethernet Header。

典型场景：

Application
     |
    TUN
     |
 Linux IP Stack
     |
   Routing
     |
    eth0


VPN 软件经常使用 TUN。

例如某个 VPN 程序可能创建：

tun0


然后：

Application
      |
     tun0
      |
  VPN Program
      |
   Encrypted
      |
     eth0
      |
    Internet

8. 创建 TAP/TUN

创建 TAP：

sudo ip tuntap add dev tap0 mode tap


创建 TUN：

sudo ip tuntap add dev tun0 mode tun


查看：

ip link show tap0
ip link show tun0


删除：

sudo ip tuntap del dev tap0 mode tap
sudo ip tuntap del dev tun0 mode tun

9. TAP/TUN 的重要理解

假设一个虚拟机使用 TAP：

VM
 |
TAP
 |
Bridge
 |
eth0
 |
Internet


虚拟机发送：

Ethernet Frame


经过 TAP 后进入 Bridge。

主机可以主要扮演：

Software Switch


而不是传统意义上的：

Router


因此：

VM
 |
TAP
 |
Bridge
 |
eth0


和：

VM
 |
IP Routing
 |
Linux Host
 |
eth0


是完全不同的网络模型。

10. veth：虚拟网线

veth 是学习 Linux 容器网络最重要的设备之一。

veth 总是成对出现：

veth-a <----------------> veth-b


一端发送的数据，会从另一端出现。

可以把它想象成：

虚拟网线


因此：

Namespace A
     |
   veth-a
     |
     |
   veth-b
     |
Namespace B


这就像两台主机之间插了一根网线。

11. 创建 veth pair
sudo ip link add veth-a type veth peer name veth-b


查看：

ip link


删除：

sudo ip link del veth-a


只删除其中一端即可，因为：

veth-a <----> veth-b


本质上是一个 pair。

12. veth 与 Network Namespace

这是一个非常重要的组合。

创建：

ns1
ns2


创建：

veth-a <----> veth-b


然后：

ns1                       ns2
 |                         |
veth-a                  veth-b


把一端放进 ns1：

sudo ip link set veth-a netns ns1


把另一端放进 ns2：

sudo ip link set veth-b netns ns2


现在：

Host
 |
 +-------------------------------+
 |                               |
 |  ns1                 ns2      |
 |   |                   |       |
 | veth-a <----------> veth-b    |
 |                               |
 +-------------------------------+


这已经是一张真正可以工作的虚拟网络。

13. Bridge：Linux 软件交换机

Bridge 可以理解成：

Linux 内核实现的软件交换机。

物理交换机：

             Switch
          /    |    \
        PC1   PC2   PC3


Linux Bridge：

             br0
          /   |   \
       veth  veth  eth0


Bridge 的核心工作是：

接收 Ethernet Frame
        |
查 MAC 地址
        |
决定从哪个端口转发


因此 Bridge 主要工作在二层。

14. Bridge 的 MAC 学习

假设：

PC1 ---- br0 ---- PC2


PC1 的 MAC：

AA:AA:AA:AA:AA:AA


PC2 的 MAC：

BB:BB:BB:BB:BB:BB


当 PC1 发包时：

PC1
 |
 | Ethernet Frame
 v
br0
 |
 +-- MAC Table
 |
 +-- AA:AA -> port1
 +-- BB:BB -> port2


Bridge 会学习：

Source MAC -> 接收端口


然后根据：

Destination MAC


决定数据应该发送到哪个端口。

15. 创建 Bridge

推荐使用 ip：

sudo ip link add br0 type bridge


启动：

sudo ip link set br0 up


查看：

ip link show br0


查看 Bridge：

bridge link


查看 MAC/FDB：

bridge fdb show


老工具 brctl 也可以：

brctl show


不过现代 Linux 环境更推荐：

ip
bridge

16. 把网卡加入 Bridge

例如：

sudo ip link set veth-a master br0


删除：

sudo ip link set veth-a nomaster


查看：

bridge link


典型结构：

                  br0
              /    |    \
             /     |     \
          veth1   veth2   eth0


此时 br0 就类似一台软件交换机。

17. Bridge 与 IP 地址

这是一个非常容易混淆的地方。

假设：

eth0
  |
 br0


如果 eth0 被加入 br0：

br0
 |
eth0


通常应该把主机的 IP 配置在：

br0


而不是：

eth0


例如：

sudo ip addr flush dev eth0
sudo ip addr add 192.168.1.10/24 dev br0
sudo ip link set br0 up


可以理解为：

             Linux Host
                 |
                br0
                 |
                eth0


Linux 主机自身通过 br0 参与三层网络。

而 eth0 更像 Bridge 的一个物理端口。

18. VLAN

VLAN 的核心思想：

在二层网络中进行逻辑隔离。

例如：

Physical Switch
+-----------------------------+
|                             |
| VLAN 10          VLAN 20    |
|                             |
+-----------------------------+


虽然设备连接在同一个物理交换网络中，但是：

VLAN 10 != VLAN 20


二者默认不能直接进行二层通信。

19. VLAN Tag

802.1Q VLAN 会在 Ethernet Frame 中加入 VLAN Tag。

可以简化理解成：

Ethernet Frame

+------+-------+----------+---------+
| MAC  | VLAN  | EtherType| Payload |
+------+-------+----------+---------+
          ^
          |
       VLAN ID


例如：

VLAN 10
VLAN 20
VLAN 30


就可以在同一个物理网络中形成不同的逻辑网络。

20. Linux 创建 VLAN

例如在 eth0 上创建 VLAN 8：

sudo ip link add link eth0 name eth0.8 type vlan id 8


启动：

sudo ip link set eth0.8 up


查看：

ip -d link show eth0.8


删除：

sudo ip link delete eth0.8

21. VLAN 与路由的关系

假设：

Host A
VLAN 10
192.168.10.10


和：

Host B
VLAN 20
192.168.20.10


A 想访问 B。

首先可能需要 ARP：

Who has 192.168.20.10?


但是 VLAN 10 的二层广播不会自然扩散到 VLAN 20。

所以：

VLAN 10
   X
VLAN 20


默认无法二层互通。

如果希望通信，需要：

VLAN 10
   |
Router / L3 Switch
   |
VLAN 20


这就是：

Inter-VLAN Routing

22. 五种设备放在一起理解

现在把本课程的核心设备放在一张图中：

                        Linux Host
+----------------------------------------------------------------+

              +------------------+
              |     Bridge       |
              |       br0        |
              +------------------+
                /       |       \
               /        |        \
            TAP        veth      eth0
             |           |
          VM/App       Namespace

TUN
 |
 +---- 用户程序
 |
 +---- Linux IP Stack


veth:

Namespace A
     |
   veth-a
     |
   veth-b
     |
Namespace B


VLAN:

eth0
 |
 +--- eth0.10
 |
 +--- eth0.20


可以记忆为：

TAP    = 虚拟二层网卡
TUN    = 虚拟三层网卡
veth   = 虚拟网线
Bridge = 虚拟交换机
VLAN   = 二层逻辑隔离

23. 常用 Linux 网络命令
23.1 查看网卡
ip link


或者：

ip -br link


推荐学习：

ip -br link


因为输出更加紧凑。

23.2 查看 IP
ip addr


或者：

ip -br addr

23.3 查看路由
ip route


例如：

default via 192.168.1.1 dev eth0
192.168.1.0/24 dev eth0 proto kernel scope link


含义：

192.168.1.0/24
    |
    +---- eth0

其他网络
    |
    +---- default gateway 192.168.1.1

23.4 查看 Neighbor/ARP

现代 Linux 推荐：

ip neigh


例如：

192.168.1.1 dev eth0 lladdr aa:bb:cc:dd:ee:ff REACHABLE

23.5 查看 Bridge
bridge link


查看 MAC/FDB：

bridge fdb show

23.6 抓包
sudo tcpdump -i eth0


指定协议：

sudo tcpdump -i eth0 icmp


指定端口：

sudo tcpdump -i eth0 port 80


查看 Ethernet Header：

sudo tcpdump -e -i eth0

24. Workshop 总览

下面开始实践。

整个 Workshop 建议按照以下顺序完成：

Lab 1
Network Namespace
       |
       v
Lab 2
veth pair
       |
       v
Lab 3
Namespace 之间通信
       |
       v
Lab 4
Linux Bridge
       |
       v
Lab 5
三个 Namespace + Bridge
       |
       v
Lab 6
TAP/TUN
       |
       v
Lab 7
VLAN
       |
       v
Lab 8
抓包分析

Workshop 1：创建 Network Namespace
目标

创建两台“虚拟主机”：

ns1
ns2


执行：

sudo ip netns add ns1
sudo ip netns add ns2


查看：

ip netns list


然后：

sudo ip netns exec ns1 ip link


观察。

你应该会发现：

lo


存在，但是没有 eth0。

为什么？

因为 Network Namespace 有自己独立的网络设备环境。

Workshop 2：创建 veth pair
目标

模拟两台主机之间插入一根网线。

创建：

sudo ip link add veth-a type veth peer name veth-b


查看：

ip link


然后：

sudo ip link set veth-a netns ns1
sudo ip link set veth-b netns ns2


现在检查：

sudo ip netns exec ns1 ip link
sudo ip netns exec ns2 ip link


应该得到：

ns1                 ns2

veth-a <----------> veth-b

Workshop 3：给两个 Namespace 配置 IP

ns1：

sudo ip netns exec ns1 ip addr add 10.0.0.1/24 dev veth-a
sudo ip netns exec ns1 ip link set veth-a up
sudo ip netns exec ns1 ip link set lo up


ns2：

sudo ip netns exec ns2 ip addr add 10.0.0.2/24 dev veth-b
sudo ip netns exec ns2 ip link set veth-b up
sudo ip netns exec ns2 ip link set lo up


查看：

sudo ip netns exec ns1 ip addr
sudo ip netns exec ns2 ip addr


测试：

sudo ip netns exec ns1 ping 10.0.0.2


如果成功：

ns1
 |
veth-a
 |
veth-b
 |
ns2


那么你已经成功创建了一个最小 Linux 虚拟网络。

Workshop 4：观察 ARP

在 ns1 执行：

sudo ip netns exec ns1 ip neigh


然后：

sudo ip netns exec ns1 ping 10.0.0.2


再次：

sudo ip netns exec ns1 ip neigh


观察 Neighbor Table。

思考：

为什么第一次 ping 之前没有对方 MAC，ping 之后出现了 MAC？

因为 IPv4 通信需要通过 ARP 将：

IP Address


解析为：

MAC Address

Workshop 5：抓包观察 veth

在 Host 上找到 veth：

ip link


使用：

sudo tcpdump -e -i veth-a


另开一个终端：

sudo ip netns exec ns1 ping 10.0.0.2


观察 tcpdump。

你应该能够看到：

ARP
ICMP Echo Request
ICMP Echo Reply


这是非常重要的一次实验。

不要只看 ping 成功。

要观察：

ARP 是怎么发生的？
ICMP 是怎么发生的？
MAC 地址是什么？

Workshop 6：使用 Bridge 连接三个 Namespace

现在创建三个 Namespace：

ns1
ns2
ns3

sudo ip netns add ns1
sudo ip netns add ns2
sudo ip netns add ns3


创建 Bridge：

sudo ip link add br0 type bridge
sudo ip link set br0 up


创建三个 veth pair：

sudo ip link add veth1 type veth peer name ns1-veth
sudo ip link add veth2 type veth peer name ns2-veth
sudo ip link add veth3 type veth peer name ns3-veth


把 Namespace 侧放入对应 Namespace：

sudo ip link set ns1-veth netns ns1
sudo ip link set ns2-veth netns ns2
sudo ip link set ns3-veth netns ns3


把 Host 侧连接到 Bridge：

sudo ip link set veth1 master br0
sudo ip link set veth2 master br0
sudo ip link set veth3 master br0


启动：

sudo ip link set veth1 up
sudo ip link set veth2 up
sudo ip link set veth3 up

Workshop 7：配置 Namespace IP

ns1：

sudo ip netns exec ns1 ip addr add 10.10.0.1/24 dev ns1-veth
sudo ip netns exec ns1 ip link set ns1-veth up
sudo ip netns exec ns1 ip link set lo up


ns2：

sudo ip netns exec ns2 ip addr add 10.10.0.2/24 dev ns2-veth
sudo ip netns exec ns2 ip link set ns2-veth up
sudo ip netns exec ns2 ip link set lo up


ns3：

sudo ip netns exec ns3 ip addr add 10.10.0.3/24 dev ns3-veth
sudo ip netns exec ns3 ip link set ns3-veth up
sudo ip netns exec ns3 ip link set lo up


测试：

sudo ip netns exec ns1 ping 10.10.0.2


然后：

sudo ip netns exec ns1 ping 10.10.0.3


最终网络：

                    br0
               /     |     \
              /      |      \
           veth1   veth2   veth3
             |       |       |
            ns1     ns2     ns3


此时：

br0 ≈ Ethernet Switch

Workshop 8：观察 Bridge 的 MAC 表

执行：

bridge fdb show


然后不断执行：

sudo ip netns exec ns1 ping 10.10.0.2


观察：

bridge fdb show


思考：

Bridge 为什么能够知道应该从哪个端口发送数据？

因为它会学习：

Source MAC -> Port


这就是交换机的 MAC Learning。

Workshop 9：创建 TAP

创建：

sudo ip tuntap add dev tap0 mode tap
sudo ip link set tap0 up


查看：

ip link show tap0


使用：

ip addr show tap0


观察：

TAP 是否拥有 MAC 地址？

思考：

为什么 TAP 需要 MAC 地址，而 TUN 不需要 Ethernet MAC？

答案与二者工作层次有关：

TAP -> Ethernet -> MAC
TUN -> IP

Workshop 10：创建 TUN

创建：

sudo ip tuntap add dev tun0 mode tun
sudo ip link set tun0 up


查看：

ip link show tun0


给它配置 IP：

sudo ip addr add 10.20.0.1/24 dev tun0


查看：

ip addr show tun0


思考：

为什么 TUN 可以直接配置 IP，而 TAP 更像一块 Ethernet 网卡？

Workshop 11：VLAN 实验

首先创建一个 VLAN：

sudo ip link add link eth0 name eth0.10 type vlan id 10


启动：

sudo ip link set eth0.10 up


查看：

ip -d link show eth0.10


你应该能看到：

vlan protocol 802.1Q id 10


再创建 VLAN 20：

sudo ip link add link eth0 name eth0.20 type vlan id 20
sudo ip link set eth0.20 up


现在：

             eth0
              |
       +------+------+
       |             |
    eth0.10       eth0.20
    VLAN 10       VLAN 20


思考：

eth0.10 和 eth0.20 为什么不能天然直接二层通信？

因为：

VLAN 10
   !=
VLAN 20


它们属于不同的二层广播域。

Workshop 12：最终综合实验

最后做一个综合拓扑：

                         Linux Host
                             |
                            br0
                     ________|________
                    /        |        \
                   /         |         \
                veth1      veth2      eth0
                  |          |
                 ns1        ns2


ns1：

10.10.10.1/24


ns2：

10.10.10.2/24


要求：

ns1 可以 ping ns2。
Bridge 可以看到两个端口。
可以观察 ARP。
可以观察 ICMP。
可以通过 bridge fdb show 观察 MAC 学习。
使用 tcpdump 抓取数据包。
解释数据包经过的每一个设备。

最终你应该能够回答：

ns1 ping ns2

↓

应用程序生成 ICMP

↓

ns1 Network Namespace

↓

路由判断

↓

ns1-veth

↓

veth1

↓

br0

↓

根据 MAC Table 决定转发端口

↓

veth2

↓

ns2-veth

↓

ns2

↓

ICMP Echo Reply

25. Workshop 思考题
基础题
TAP 和 TUN 最大的区别是什么？
为什么 TAP 可以处理 MAC 地址？
为什么 TUN 更适合 VPN？
veth 为什么一定是 pair？
Bridge 和 veth 分别解决什么问题？
Bridge 为什么可以模拟交换机？
VLAN 为什么能够隔离广播域？
Network Namespace 为什么可以模拟独立主机？
进阶题
为什么将 eth0 加入 Bridge 后，通常把 IP 放到 br0？
Bridge 和 Linux Routing 有什么区别？
一个数据包经过 Bridge 时，是否一定经过 Linux IP Layer？
一个数据包什么时候会进入 Linux IP Layer？
为什么 Bridge 可以转发一个不属于本机 IP 的 Ethernet Frame？
为什么两个不同 VLAN 默认不能直接通信？
如何实现 VLAN 10 和 VLAN 20 之间的通信？
TAP + Bridge 为什么适合虚拟机？
veth + Namespace 为什么适合容器？
TUN + 用户态程序为什么适合 VPN？
26. 一张表总结所有知识点
技术	类比	层次	典型用途
Network Namespace	虚拟主机	-	网络隔离
veth pair	虚拟网线	L2	连接 Namespace
Bridge	软件交换机	L2	二层转发
TAP	虚拟 Ethernet 网卡	L2	VM、用户态网络程序
TUN	虚拟 IP 网卡	L3	VPN
VLAN	虚拟二层网络	L2	网络隔离
eth0	物理网卡	L2/L3	连接外部网络
27. 最重要的记忆口诀

建议学员记住下面这句话：

Namespace 是“房间”
veth 是“网线”
Bridge 是“交换机”
TAP 是“虚拟网卡”
TUN 是“虚拟三层接口”
VLAN 是“二层隔离”
Routing 是“三层转发”


把这些概念组合起来：

        Namespace
            |
          veth
            |
            v
         Bridge
        /      \
     veth      TAP
      |          |
 Namespace       VM


再加入 VLAN：

                    eth0
                      |
                +-----+-----+
                |           |
             VLAN 10     VLAN 20
                |           |
             Network A   Network B


最后加入 TUN/VPN：

Application
     |
    TUN
     |
VPN Program
     |
Encrypted Packet
     |
    eth0
     |
 Internet


当能够把这些图画出来，并且能够用 ip link、ip addr、ip route、ip neigh、bridge 和 tcpdump 验证图中的每一步时，就基本掌握了 Linux 虚拟网络的核心知识。

28. 培训后的最终能力目标

学员最终应该能够看到一个 Linux 网络拓扑后，不再只问：

“这个命令怎么写？”

而是首先问：

1. 这是二层还是三层？

2. 数据包从哪里进入？

3. 数据包经过哪个网络设备？

4. 谁负责转发？

5. 谁负责路由？

6. 谁负责 MAC 学习？

7. 数据包是否进入 Linux IP Stack？

8. 是否跨越 Network Namespace？

9. 是否经过 Bridge？

10. 是否带 VLAN Tag？


掌握这套分析方法之后，Docker、Kubernetes CNI、Open vSwitch、虚拟机网络、VPN、Linux Router 等更复杂的网络技术，本质上都可以继续从这些基础组件逐层推导出来。