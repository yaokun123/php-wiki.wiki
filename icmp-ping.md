# ICMP[INTERNET CONTROL MESSAGE PROTOCOL]

## 一、简介
```
ICMP全名为(INTERNET CONTROL MESSAGE PROTOCOL)网络控制消息协议。
ICMP的协议号为1。
ICMP报文就像是IP报文的小弟，总顶着IP报文的名头出来混
因为ICMP报文是在IP报文内部的，如图：

|ip首部|ICMP报文|
```

> ICMP属于TCP/IP协议族，工作在网络层(第三层)，用于在IP主机、路由器之间传递控制消息。

> 控制消息是指网络通不通、主机是否可达、路由是否可用等网络本身的消息。这些控制消息虽然并不传输用户数据，但是对于用户数据的传递起着重要的作用。

## 二、ICMP典型运用—ping
```
ping -t    //一直ping下去
ping -l    //使用大包ping
ping -i    //更改数据包的TTL时间。能够跟踪数据包途径的路由器
```

## 二、pathping(windows)
跟踪数据包路径，计算丢包情况

## 三、ICMP典型运用—Tracert
在路由器上跟踪数据包路径的命令