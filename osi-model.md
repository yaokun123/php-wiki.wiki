* [物理层](osi-物理层)
# OSI七层模型

## 一、应用层

## 二、表示层

## 三、会话层

## 四、传输层

## 五、网络层
![](https://github.com/yaokun123/images/blob/master/github/osi/%E7%BD%91%E7%BB%9C%E5%B1%82.png)

## 六、数据链路层
### 6.1、数据链路层基本概念及基本问题

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%95%B0%E6%8D%AE%E9%93%BE%E8%B7%AF%E5%B1%82%E7%9A%84%E7%AE%80%E5%8D%95%E6%A8%A1%E5%9E%8B.png)

> 基本概念

```
链路(link)：是一条点到点的物理线路，中间没有任何其他的交换节点。
    一条链路只是一条通路的一个组成部分
数据链路(data link)：除了物理线路外，还必须有通信协议来控制这些数据的传输。
若把实现这些协议的硬件和软件加到链路上，就构成了数据链路。
    现最常见的方法是使用适配器（即网卡）来实现这些协议的硬件和软件。
    一般的适配器都包括了数据链路层和物理层这两层的功能。
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%95%B0%E6%8D%AE%E9%93%BE%E8%B7%AF%E5%B1%82-%E5%B8%A7.png)

> 三个基本问题

```
1、封装成帧
2、透明传输
3、差错检测
传输过程中可能会产生比特差错：1可能会变成0而0也可能变成1。
在一段时间内，传输错误的比特占所传输比特总数的比率成为误码率BER(Bit Error Rate)
误码率与信噪比有很大的关系
为了保证数据传输的可靠性，在计算机网络传输数据时，必须采用各种差错检测措施。

帧检验序列FCS
在数据后面添加上的冗余码称为帧检验序列FCS(Frame Check Sequence)。
循环冗余检验CRC和帧检验序列并不等同。
    CRC是一种常见的检错方法，而FCS是添加在数据后面的冗余码。
    FCS可以用CRC这种方法得出，但CRC并非用来获取FCS的唯一方法。

检验：
    若得出的余数R=0，则判断这个帧没有差错，就接受(Accept)
    若余数R!=0，则判定这个帧有差错，就丢弃
特点：
    但这种检测方法不能确定究竟是哪一个或哪几个比特出现了差错。
    只要经过严格的挑选，并使用位数足够多的余数P，那么出现检测不到的差错的概率就很小。
```

> 封装成帧

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%B0%81%E8%A3%85%E6%88%90%E5%B8%A7.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E7%94%A8%E6%8E%A7%E5%88%B6%E5%AD%97%E7%AC%A6%E8%BF%9B%E8%A1%8C%E5%B8%A7%E5%AE%9A%E7%95%8C%E7%9A%84%E6%96%B9%E6%B3%95%E4%B8%BE%E4%BE%8B.png)

> 透明传输

![](https://github.com/yaokun123/images/blob/master/github/osi/%E9%80%8F%E6%98%8E%E4%BC%A0%E8%BE%93.png)

> 字节填充解决透明传输问题

![](https://github.com/yaokun123/images/blob/master/github/osi/%E7%94%A8%E5%AD%97%E8%8A%82%E5%A1%AB%E5%85%85%E6%B3%95%E8%A7%A3%E5%86%B3%E9%80%8F%E6%98%8E%E4%BC%A0%E8%BE%93%E7%9A%84%E9%97%AE%E9%A2%98.png)

> 循环冗余进行差错检测

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%BE%AA%E7%8E%AF%E5%86%97%E4%BD%99%E6%A3%80%E9%AA%8C%E8%AE%A1%E7%AE%97%E8%BF%87%E7%A8%8B.png)

### 6.2、两种情况下的数据链路层

> 使用点对点信道的数据链路层

```
这种信道使用一对一的点对点通信方式

现在全世界使用给最多的数据链路层协议是点对点协议(Point-to-Point-Protocol)
用户使用拨号电话线接入互联网时，一般都是使用ppp协议。

ppp协议应该满足的要求：
1、简单-这是首要的要求
2、封装成帧
3、透明性
4、多种网络层协议
5、多种类型链路
6、差错检测
7、检测连接状态
8、最大传送单元
9、网络层地址协商
10、数据压缩协商

ppp协议不需要满足的要求
1、纠错
2、流量控制
3、序号
4、多点线路
5、半双工或单工链路
```

![](https://github.com/yaokun123/images/blob/master/github/osi/ppp%E5%8D%8F%E8%AE%AE%E4%BD%BF%E7%94%A8%E5%9C%BA%E5%90%88.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/ppp%E5%8D%8F%E8%AE%AE%E7%9A%84%E7%BB%84%E6%88%90.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/ppp%E5%8D%8F%E8%AE%AE%E7%9A%84%E5%B8%A7%E6%A0%BC%E5%BC%8F.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/ppp%E5%8D%8F%E8%AE%AE%E5%B8%A7%E6%A0%BC%E5%BC%8F2.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/ppp%E5%8D%8F%E8%AE%AE%E7%9A%84%E5%AD%97%E8%8A%82%E5%A1%AB%E5%85%85.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/ppp%E5%8D%8F%E8%AE%AE%E9%9B%B6%E6%AF%94%E7%89%B9%E5%A1%AB%E5%85%85%E6%96%B9%E6%B3%95.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%9F%A5%E7%9C%8B%E8%B7%AF%E7%94%B1%E5%99%A8%E9%93%BE%E8%B7%AF%E5%B1%82%E5%8D%8F%E8%AE%AE.png)

将HDLC协议改成PPP协议。ppp协议还支持实名验证
```
config t
interface serial 3/0
encapsulation ppp
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%9F%A5%E7%9C%8B%E8%B7%AF%E7%94%B1%E5%99%A8%E9%93%BE%E8%B7%AF%E5%B1%82%E5%8D%8F%E8%AE%AE2.png)


> 使用广播信道的数据链路层（集线器/总线型----交换机不是这个机制）

```
这种信道使用一对多的广播通信方式，因此过程比较复杂。广播信道上连接的主机很多，
因此必须使用专用的共享信道协议来协调这些主机的数据发送。
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E8%AE%A4%E8%AF%86%E4%BB%A5%E5%A4%AA%E7%BD%91.png)

```
载波监听多点接入/碰撞检测 以太网使用CSMA/CD协议
CSMA/CD表示Carrier Sense Multiple Access with Collision Detection。
多点接入：表示许多计算机以多点接入的方式连接载一根总线上。
载波监听：是指每一个站在发送数据之前先要检测一下总线上是否有其他计算机在发送数据，如果有，则暂时不要发送数据
         以免发生碰撞。载波监听就是用电子技术检测总线上有没有其他计算机发送的数据信号。

碰撞检测：就是计算机边发送数据边检测信道上的信号电压大小。
    当几个站同时在总线上发数据时，总线上的信号电压摆动值将会增大（互相叠加）。
    当一个站检测到的信号电压摆动值超过一定的门限值时，就认为总线上至少有两个站同时在发送数据，表明产生了碰撞。
    所谓“碰撞”就是发生冲突。因此“碰撞检测”也称“冲突检测”

检测到碰撞后：
    在发生碰撞时，总线上传输的信号产生严重的失真，无法从中恢复出有用的信息来。
    每一个正在发送数据的站，一旦发现总线上出现了碰撞，就要立即停止发送，免得继续浪费网络资源，然后等待一段时间后再次发送。

使用CSMA/CD协议的以太网不能进行全双工通信而只能进行双向交替通信（半双工通信）
每个站在发送数据之后的一小段时间内，存在着遭遇碰撞的可能性。
这种发送的不确定性使整个以太网的平均通信量小于以太网的最高数据率。
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BC%A0%E6%92%AD%E6%97%B6%E5%BB%B6%E5%AF%B9%E8%BD%BD%E6%B3%A2%E5%B8%A7%E5%90%AC%E7%9A%84%E5%BD%B1%E5%93%8D2.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BC%A0%E6%92%AD%E6%97%B6%E5%BB%B6%E5%AF%B9%E8%BD%BD%E6%B3%A2%E5%B8%A7%E5%90%AC%E7%9A%84%E5%BD%B1%E5%93%8D.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BA%89%E7%94%A8%E6%9C%9F.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BA%8C%E8%BF%9B%E5%88%B6%E6%8C%87%E6%95%B0%E7%B1%BB%E5%9E%8B%E9%80%80%E9%81%BF%E7%AE%97%E6%B3%95.png)

### 6.3、以太局域网（以太网）

> 以太网的两个标准

```
DIX Ethernet V2是世界上第一个局域网产品（以太网）的规约/
IEEE的802.3标准
    DIX Ethernet V2标准与IEEE的802.3标准只有很小的差别，因此可以将802.3局域网简称“以太网”
    严格来说，“以太网”应当是指符合DIX Ethernet V2标准的局域网
``` 

> 以太网与数据链路层的两个子层

```
为了使数据链路层更好的适应多种局域网标准，802委员会就将局域网的数据链路层分为两个子层：
逻辑链路控制LLC(Logical Link Control)子层
媒体接入控制MAC(Medium Access Control)子层

与接入到传输媒体有关的内容都放在MAC子层，而LLC子层则与传输媒体无关，不管采用何种协议的局域网对LLC子层来说都是透明的。
由于TCP/IP体系经常使用的局域网是DIX Ethernet V2而不是IEEE的802.3标准中的几种局域网，因此现在802委员会制定了逻辑
链路控制子层LLC（即802标准）的作用已经不大了。
很多厂商生产的适配器上就仅装有MAC协议而没有LLC协议
```

> 以太网提供的服务

```
以太网提供的是不可靠的交付，即尽最大努力的交付。
当接收站收到有差错的数据帧时就丢弃此帧，其他什么也不做。差错的纠正由高层来决定。
如果高层发现丢失了一些数据而进行重传，但以太网并不知道这是一个重传的帧，而是当作一个新的数据帧来发送。
```

> 拓扑

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BB%A5%E5%A4%AA%E7%BD%91%E7%9A%84%E6%98%9F%E5%9E%8B%E6%8B%93%E6%89%91.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E9%9B%86%E7%BA%BF%E5%99%A8%E7%9A%84%E4%B8%80%E4%BA%9B%E7%89%B9%E7%82%B9.png)

> 以太网的信道利用率

```
以太网的信道被占用的情况
争用期长度位2t，即端到端传播时延的两倍。检测到碰撞后不发送干扰信号。
帧长为L(bit)，数据发送速率为C(b/s)，因而帧的发送时间位L/C=T(s)。
```

> MAC层

```
在局域网中，硬件地址又称为物理地址，或MAC地址。
802标准所说的地址严格地讲应当是每一站的名字或标识符。
但鉴于大家都早已习惯了将这种48位的“名字”称为地址，所以本书也采用这种习惯用法，尽管这种说法并不太严格。

IEEE的注册管理机构RA负责向厂家分配地址字段的前三个字节（即高位24位）
地址字段中的后三个字节（即低位24位）由厂家自行指派，称为“扩展标识符”，必须保证生产出的适配器没有重复地址。
一个地址可以生成2的24次方个不同的地址，这种48位地址称为MAC-48，它的通用名称是EUI-48。
MAC地址实际上就是适配器地址或适配器标识符EUI-48
```

> 适配器检查MAC地址

```
适配器从网络中每收到一个MAC帧就首先用硬件检查帧中的MAC地址。
如果是发往本站的帧则收下，然后再进行其他处理。
否则就将此帧丢弃，不再进行其他处理。

“发往本站的帧”包括以下三种帧
单播(unicate)帧（一对一）
广播(broadcast)帧（一对全体）
多播(multicast)帧（一对多）
```

> MAC帧格式

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%95%B0%E6%8D%AE%E9%93%BE%E8%B7%AF%E5%B1%82.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BB%A5%E5%A4%AA%E7%BD%91%E5%B8%A7%E6%A0%BC%E5%BC%8F.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BB%A5%E5%A4%AA%E7%BD%91%E5%B8%A7%E6%A0%BC%E5%BC%8F2.png)

> 无效的MAC帧
```
帧的长度不是整数个字节。
用收到的帧检测序列FCS查出有差错
数据字段的长度不在46-1500字节之间。
有效的MAC帧长度位64-1518之间。
对于检查出的无效MAC帧就简单地丢弃。以太网不负责重传丢弃的帧。
```

> 帧间最小间隔

```
帧间最小间隔为9.6微妙，相当于96bit的发送时间。
一个站在检测到总线开始空闲后，还要等9.6微妙才能再次发送数据。
这样做是为了使刚刚收到的数据帧在站的接受缓存来得及清理，做好接受下一帧的准备。
```

### 6.4、扩展以太网

> 在物理层-距离扩展

![](https://github.com/yaokun123/images/blob/master/github/osi/%E8%B7%9D%E7%A6%BB%E6%89%A9%E5%B1%95%E4%BB%A5%E5%A4%AA%E7%BD%91.png)

> 在物理层-数量扩展

```
用集线器扩展局域网的优点：
    使原来属于不同碰撞域的局域网上的计算机能够进行垮碰撞域的通信。
    扩大了局域网覆盖的地理范围。
用集线器扩展局域网的缺点：
    碰撞域增大了，但总的冲突量并未提高。
    如果不同的碰撞域使用不同的数据率，那么就不能用集线器将它们互连起来。
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%95%B0%E9%87%8F%E6%89%A9%E5%B1%95%E4%BB%A5%E5%A4%AA%E7%BD%91.png)

> 在数据链路层

```
在数据链路层扩展局域网是使用网桥。
网桥工作在数据链路层，它根据MAC地址帧的目的地址对收到的帧进行转发。
网桥具有过滤帧的功能。当网桥收到一个帧时，并不是向所有的接口转发此帧，而是先检查此帧的目的MAC地址
然后在确定将该帧转发到哪个接口。
```

### 6.5、高速以太网

> 100BASE-T以太网
```
速率达到或超过100M/s的以太网称为高速以太网。
在双绞线上传送100M/s基带信号的星型拓扑以太网，任使用IEEE802.3的CSMA/CD协议。
100BASE-T以太网又称快速以太网(Fast Etherent)

100BASE-T特点：
可在全双工方式下工作而无冲突发生。因此不需要使用CSMA/CD协议。
MAC帧格式任然是802.3标准规定。
保持最短帧长不变(64字节)，但将一个网段的最大电缆长度减小到100m。
帧间时间间隔从原来的9.6微妙，改为现在的0.96微妙。
```

> Gb以太网
```
允许在1Gb/s下全双工和半双工两种方式工作。
使用802.3协议规定的帧格式。
在半双工方式下使用CSMA/CD协议，全双工方式不需要使用CSMA/CD协议
与10BASE-T和100BASE-T技术向后兼容
```

## 七、物理层

### 7.1、物理层的基本概念
物理层解决如何在连接各种计算机的**传输媒体**（光纤、双绞线、无线）上传输**数据比特流**，而不是指具体的传输媒体。

物理层的主要任务描述为：确定传输媒体的接口的一些特性，即：
```
1、机械特性：例接口形状、大小，引线数目
2、电器特性：例规定电压范围（-5v到+5v）
3、功能特性：例规定+5V表示1，-5v表示0
4、过程特性：也称规程特性，规定建立连接时各个相关部件的工作步骤
```

### 7.2、数据通信的基础知识
数据通信不仅仅是计算机的数据通信，还涵盖了其他类型的数据通信（电视电话信号等）

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%85%B8%E5%9E%8B%E7%9A%84%E6%95%B0%E6%8D%AE%E9%80%9A%E4%BF%A1%E6%A8%A1%E5%9E%8B.png)

> 相关术语

```
通信的目的是传送信息
数据(data)：运送消息的实体
信号(signal)数据的电气或电磁的表现
    模拟信号：代表消息的参数的取值是连续的
    数字信号：代表消息的参数的取值是离散的
码元(code)：在使用时间域的波形表示数字信号时，则代表不同离散数值的基本波形就称为码元

在数字通信中常常用时间间隔相同的符号来表示一个二进制数字，这样的时间间隔内的信号称为二进制码元。
而这个间隔被称为码元长度，1码元可以携带nbit的信息量。
```

> 有关信道的几个基本概念

```
信道一般表示向一个方向传送信息的媒体。所以咱们平常的通信线路往往包含一条发送信息的信道和一条接收信息的信道。

单向通信（单工通信）：只能有一个方向的通信而没有反方向的交互。（电视机<-电视台）
双向交替通信（半双工通信）：通信的双方都可以发送信息，但不能双方同时发送，当然也不能同时接受（对讲机）
双向通信（全双工通信）：通信的双方可以同时发送和接受信息（电话机）
```

> 基带(baseband)信号和带通(band pass)信号

```
基带信号(即基本频带信号)：来自信源的信号。像计算机输出的代表各种文字或图像文件的数据信号都属于基带信号。
基带信号就是发出的直接表达了要传输的信息的信号，比如我们说话的声波就是基带信号。

带通信号；把基带信号经过载波调制后，把信号的频率范围搬移到较高的频段以便在信道中传输（即仅在一段频范围内能够通过信道）

因此在传输距离较近时，计算机网络都采用基带传输方式，由于在近距离范围内基带信号的衰减不大，从而信号内容不会发生变化。
如从计算机到监视器、打印机等外设的信号就是基带传输的。
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%9F%BA%E5%B8%A6%E4%BF%A1%E5%8F%B7%E5%92%8C%E5%B8%A6%E9%80%9A%E4%BF%A1%E5%8F%B7.png)

> 几种最基本的调制方法

```
调幅(AM)：载波的振幅随基带数字信号而变化
调频(FM)：载波的频率随基带数字信号而变化
调相(PM)：载波的初始相位随基带数字信号而变化
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%AF%B9%E5%9F%BA%E5%B8%A6%E6%95%B0%E5%AD%97%E4%BF%A1%E5%8F%B7%E7%9A%84%E5%87%A0%E7%A7%8D%E8%B0%83%E5%88%B6%E6%96%B9%E6%B3%95.png)

> 常用编码

```
单极性不归零码
    只使用一个电压值，用高电平表示1，没电压表示0
双极性不归零码
    用正电平和负电平表示而二进制数据的1和0，正负幅值相等。
单极性归零码
    单极性归零码（RZ）即是以高电平和零电平分别表示二进制码1和0，
    而且在发送码1时高电平在整个码元期间T只持续一段时间t，其余时间返回零电平
双极性归零码
    正负零三个电平，信号本身携带同步信息
曼彻斯特编码
差分曼彻斯特编码
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%B8%B8%E7%94%A8%E7%BC%96%E7%A0%81.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%9B%BC%E5%BD%BB%E6%96%AF%E7%89%B9%E7%BC%96%E7%A0%81.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%B7%AE%E5%88%86%E6%9B%BC%E5%BD%BB%E6%96%AF%E7%89%B9.png)

> 信道极限容量

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BF%A1%E9%81%93%E6%9E%81%E9%99%90%E5%AE%B9%E9%87%8F.png)

> 奈氏准则

```
在假定的理想条件下，为避免码间串扰，码元的传输速率的上限值。
在任何信道中，码元传输的速率是有上限的，否则就会出现码间串扰问题，是接收端对码元的判决（即识别）成为不可能。
如果信道的频率越宽，也就是能够通过的信号高频分量越多，那么就可以用更高的速率传送码元而不出现码间串扰。
```

> 香农公式
### 7.3、物理层下面的传输介质
> 导向传输媒体

```
导向传输媒体中，电磁波沿着固体媒体传播。
双绞线
    屏蔽双绞线STP
    无蔽双绞线UTP
同轴电缆
    50欧同轴电缆：用于数字传输，由于多用于基带传输，也叫基带同轴电缆。
    75欧同轴电缆：用于模拟传输，即宽带同轴电缆。
光纤
    多摸光纤
    单模光纤
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%90%84%E7%A7%8D%E7%94%B5%E7%BC%86.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%AE%9E%E9%99%85%E5%9B%BE%E7%89%87.png)

> 非导向传输媒体
```
非导向传输媒体就是指自由空间，其中的电磁波传输被称为无线传输。
无线传输所使用的频段很广。
短波通信主要是靠电离层的反射，但短波信道的通信质量较差。
微波在空间主要是直线传播
    地面微波接力通信
    卫星通信
```

> 物理层设备-集线器

```
工作特点：它在网络中只起到信号放大和重发作用，其目的是扩大网络的传输范围，而不具备信号的定向传送能力
最大传输距离：100m
集线器是一个大的冲突域
```

### 7.4、信道复用技术
![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BF%A1%E9%81%93%E5%A4%8D%E7%94%A8%E6%8A%80%E6%9C%AF.png)

> 频分复用

![](https://github.com/yaokun123/images/blob/master/github/osi/%E9%A2%91%E5%88%86%E5%A4%8D%E7%94%A8FDM.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E9%A2%91%E5%88%86%E5%A4%8D%E7%94%A82.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E9%A2%91%E5%88%86%E5%A4%8D%E7%94%A83.png)

> 时分复用
```
时分复用可能会造成线路资源的浪费
使用时分复用系统传送计算机数据时，由于计算机数据的突发性质，用户对分配到的子信道的利用率一般是不高的。
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%97%B6%E5%88%86%E5%A4%8D%E7%94%A8TMD.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%97%B6%E5%88%86%E5%A4%8D%E7%94%A82.png)

> 统计时分复用

![](https://github.com/yaokun123/images/blob/master/github/osi/%E7%BB%9F%E8%AE%A1%E6%97%B6%E5%88%86%E5%A4%8D%E7%94%A8STDM.png)

> 波分复用

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%B3%A2%E5%88%86%E5%A4%8D%E7%94%A8WDM.png)
### 7.5、数字传输系统
![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%95%B0%E5%AD%97%E4%BC%A0%E8%BE%93%E7%B3%BB%E7%BB%9F.png)

### 7.6、宽带接入技术

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%AE%BD%E5%B8%A6%E6%8E%A5%E5%85%A5%E6%8A%80%E6%9C%AF.png)

> ADSL的特点
```
上行和下行带宽做成不对称的
ADSL在用户线的两端各安装一个ADSL解调器
我国目前采用的方案是 离散多音调DMT调制技术
```

> DMT技术

![](https://github.com/yaokun123/images/blob/master/github/osi/DMT%E6%8A%80%E6%9C%AF.png)

![](https://github.com/yaokun123/images/blob/master/github/osi/DMT%E6%8A%80%E6%9C%AF2.png)

> HFC
```
具有很宽的频带
能够利用已经有相当大的覆盖面的有限电视网
```

> FTTx(光纤到...)