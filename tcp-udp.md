# 传输层协议

## 一、TCP(Transmission Control Protocol传输控制协议)协议
将要传输的文件分块传输，建立会话 可靠传输 流量控制

> tcp如何实现可靠传输

```
自动重传请求ARQ(Automatic repeatre Quest)
ARQ表明重传的请求是自动进行的。接收方不需要请求发送方重传某个出错的分组。

以字节为单位的滑动窗口技术
```
> tcp协议如何实现流量控制

```
不断调整window size的大小来实现
```

> tcp协议如何避免网络拥塞

```

```

> tcp的传输连接管理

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
## 二、UDP(User Data Protocol，用户数据报协议)协议
一个数据包就能完成数据通信不需要分块，不需要建立会话 不可靠传输 不需要流量控制

广播/多播使用的就是UDP

## 三、常见的应用层协议使用的端口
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

## 四、服务和应用层协议之间的关系
```
1、服务使用TCP或UDP的端口侦听客户端请求。
2、客户端使用IP地址定位服务，使用目标端口定位服务。
3、可以在服务器网卡上设置只开放必要的端口，实现网络安全。
```
