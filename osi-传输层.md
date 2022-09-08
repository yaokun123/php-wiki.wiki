## 一、传输层的功能

## 二、传输层协议TCP和UDP
```
TCP（Transmission Control Protocol）传输控制协议
    需要将传输的文件分段  建立会话  可靠传输  流量控制
UDP（User Data Protocol）用户数据包协议
    一个数据包就能够完成数据通信  不需要建立会话  不可靠传输  不需要流量控制
------------------------------------------------------------------------
传输层协议与应用层协议的关系
http = tcp + 80
https = tcp + 443
RDP（远程桌面） = tcp + 3389
ftp = tcp + 21
共享文件夹 = tcp + 445
SMTP（发邮件） = tcp + 25
POP3（收邮件） = tcp + 110
telnet = tcp + 23
dns = udp + 53
------------------------------------------------------------------------
服务和应用层的关系
    服务使用TCP或UDP的端口监听客户端的请求
    客户端使用IP地址定位服务器，使用目标端口定位服务
    可以在服务器网卡上设置只开放必要的端口，实现服务器网络安全
```

## 三、网络安全

## 四、TCP可靠传输的实现

> 可靠传输的工作原理---停止等待协议

![](https://github.com/yaokun123/images/blob/master/github/osi/%E5%8F%AF%E9%9D%A0%E4%BC%A0%E8%BE%93%E7%9A%84%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86.png)

> 确认丢失和确认迟到

![](https://github.com/yaokun123/images/blob/master/github/osi/%E7%A1%AE%E8%AE%A4%E4%B8%A2%E5%A4%B1%E5%92%8C%E7%A1%AE%E8%AE%A4%E8%BF%9F%E5%88%B0.png)

```
可靠通信的实现
使用上述确认和重传极致，我们就可以在不可靠的传输网络上实现可靠的通信。
在这种可靠传输协议常称为自动重传请求ARQ(Automatic Repeat reQuest)
ARQ表明重传的请求是自动进行的。接收方不需要请求发送方重传某个出错的分组。
```

> 信道利用率-停止等待协议

![](https://github.com/yaokun123/images/blob/master/github/osi/%E4%BF%A1%E9%81%93%E5%88%A9%E7%94%A8%E7%8E%87-%E5%81%9C%E6%AD%A2%E7%AD%89%E5%BE%85%E5%8D%8F%E8%AE%AE.png)

> 流水线传输

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%B5%81%E6%B0%B4%E7%BA%BF%E4%BC%A0%E8%BE%93.png)

> 连续ARQ协议

![](https://github.com/yaokun123/images/blob/master/github/osi/%E8%BF%9E%E7%BB%ADARQ%E5%8D%8F%E8%AE%AE.png)

> 累计确认

```
接收方一般采用累积确认的方式
有点是：容易实现，信道利用率高
缺点是：不能向发送方反映出接收方已经正确收到的所有分组的信息
```

> TCP报文段的首部格式

![](https://github.com/yaokun123/images/blob/master/github/osi/TCP%E6%8A%A5%E6%96%87%E6%AE%B5%E7%9A%84%E9%A6%96%E9%83%A8%E6%A0%BC%E5%BC%8F.png)

```
源端口：
目的端口：
序号：这个段的第一个字节是整个文件的第多少个字节
确认号：下一个数据包该发第多少个字节
数据偏移：确定TCP首部有多长
保留：没用
---------------------------------------------------------
URG：告诉计算机数据加急传输，不要再排队（例如传输文件contrl+c）发送端插队
ACK：0表示确认号无效，1表示确认号有效
PSH：接收端插队
RST：1代表会话出现错误，释放连接
SYN：1代表是建立会话的数据包（SYN攻击器、Land）
FIN：1代表是要发送的最后一个数据包
---------------------------------------------------------
窗口：接受/发送缓存大小
检验和：校验首部和数据两部分
紧急指针：URG为1的时候才有用，数据包中前多少个字节是要紧急处理的
---------------------------------------------------------
选项/填充：可选的（包含选择性确认）
```

> TCP如何实现可靠传输

```
以字节为单位的滑动窗口技术
```

> 超时重传时间的选择

![](https://github.com/yaokun123/images/blob/master/github/osi/%E8%B6%85%E6%97%B6%E9%87%8D%E4%BC%A0%E6%97%B6%E9%97%B4%E7%9A%84%E9%80%89%E6%8B%A9.png)

## 五、TCP的流量控制

通过接收端告诉发送端接受窗口有多大（不断调整窗口大小来实现）

## 六、TCP的拥塞控制

> 拥塞控制的一般原理 

```
出现拥塞的条件：
    对资源需求的总和  > 可用资源

拥塞控制是一个全局性的过程，涉及到所有的主机、所有的路由器，
以及与降低网络传输性能有关的所有因素

流量控制装置往往指在给定的发送端和接受端之间的点对点通信量的控制，
它所要做的就是抑制发送端发送数据的速率，以便使接收端来得及接受。
```

> 拥塞控制所起的作用

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%8B%A5%E5%A1%9E%E6%8E%A7%E5%88%B6%E6%89%80%E8%B5%B7%E7%9A%84%E4%BD%9C%E7%94%A8.png)

> 慢开始和拥塞避免

```
发送方维持拥塞窗口cwnd(congestion window)

发送方控制拥塞窗口的原则是：
    只要网络没有出现拥塞，拥塞窗口就再增加一些，以便把更多的分组发送出去。
    只要网络出现拥塞，拥塞窗口就减小一些，以减少注入到网络中的分组数。

注意：
拥塞避免并非指完全能够避免了拥塞，利用以上的措施要完全避免网络拥塞还是不可能的。
拥塞避免是说在拥塞避免阶段把拥塞窗口控制为按线性规律增长，使网络比较不容易出现拥塞
```

> 慢开始算法的原理

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%85%A2%E5%BC%80%E5%A7%8B%E7%AE%97%E6%B3%95%E7%9A%84%E5%8E%9F%E7%90%86.png)

> 慢开始和拥塞避免算法的实现举例

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%85%A2%E5%BC%80%E5%A7%8B%E5%92%8C%E6%8B%A5%E5%A1%9E%E9%81%BF%E5%85%8D%E7%AE%97%E6%B3%95%E7%9A%84%E5%AE%9E%E7%8E%B0%E4%B8%BE%E4%BE%8B.png)



## 七、TCP的运输连接管理

```
传输连接有三个阶段，即：连接建立、数据传送、连接关闭
tcp连接的建立都是采用客户端服务器方式
主动发起连接建立的应用进程叫做客户端（client）
被动等待连接建立的应用进程叫做服务器（server）

TCP用三次握手建立连接
SYN=1,ACK=0(确认标记无用),seq=x(序号)
SYN=1,ACK=1,seq=y,ack=x+1(确认号)
SYN=0,ACK=1,seq=x+1,ack=y+1
```

![](https://github.com/yaokun123/images/blob/master/github/tcpip/tcp-connect.png)
![](https://github.com/yaokun123/images/blob/master/github/tcpip/tcp-connect-close.png)

## 八、常见的应用层协议使用的端口
```
http = TCP + 80
https = TCP + 443
rdp = TCP + 3389
ftp = TCP + 21/20
共享文件夹 = TCP + 445
SMTP = TCP + 25
POP3 = TCP + 110
telnet = TCP + 23
SQLSERVER = TCP + 1433

DNS = UDP + 53


熟知端口0-1023
登记端口1024-49151
客户端端口49152-65535
```