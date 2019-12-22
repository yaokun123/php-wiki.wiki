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

## 六、TCP的拥塞控制

## 七、TCP的运输连接管理