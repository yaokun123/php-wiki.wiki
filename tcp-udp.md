# 传输层协议

## 一、TCP(Transmission Control Protocol传输控制协议)协议
将要传输的文件分块传输，建立会话 可靠传输 流量控制

## 二、UDP(User Data Protocol，用户数据报协议)协议
一个数据包就能完成数据通信不需要分块，不需要建立会话 不可靠传输 不需要流量控制

广播/多播使用的就是UDP

## 三、常见的应用层协议使用的端口
```
http = TCP + 80
https = TCP + 443
rdp = TCP + 3389
ftp = TCP + 21
共享文件夹 = TCP + 445
SMTP = TCP + 25
POP3 = TCP + 110
telnet = TCP + 23
SQLSERVER = TCP + 1433

DNS = UDP + 53
```

## 四、服务和应用层协议之间的关系
```
1、服务使用TCP或UDP的端口侦听客户端请求。
2、客户端使用IP地址定位服务，使用目标端口定位服务。
3、可以在服务器网卡上设置只开放必要的端口，实现网络安全。
```
