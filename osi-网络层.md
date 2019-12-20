## 五、网络层
网络层负责在不同网络之间转发数据包，基于数据包的IP地址转发。不负责丢失重传，也不负责顺序。
## 5.1网络层提供的服务

![](https://github.com/yaokun123/images/blob/master/github/osi/%E7%BD%91%E7%BB%9C%E5%B1%82%E6%8F%90%E4%BE%9B%E7%9A%84%E6%9C%8D%E5%8A%A1.png)

> 数据包在网络中的传输

![](https://github.com/yaokun123/images/blob/master/github/osi/%E6%95%B0%E6%8D%AE%E5%8C%85%E5%9C%A8%E7%BD%91%E7%BB%9C%E7%9A%84%E4%BC%A0%E9%80%81.png)

## 5.2网络层如何转发数据包

## 5.3网络设备和OSI参考模型

> 通信示意图

![](https://github.com/yaokun123/images/blob/master/github/tcpip/%E9%80%9A%E4%BF%A1%E7%A4%BA%E6%84%8F%E5%9B%BE.png)

## 5.4网络层协议

> TCP/IP协议之间的 层次

![](https://github.com/yaokun123/images/blob/master/github/tcpip/iso.png)

## 5.5IP协议

## 5.6ARP协议

[点击查看ARP](https://github.com/yaokun123/php-wiki/wiki/arp)

## 5.7网络控制报文协议ICMP

[点击查看ICMP](https://github.com/yaokun123/php-wiki/wiki/icmp-ping)

## 5.7Internet组播管理协议IGMP

## 5.8IP数据包格式

> ip数据包

```
一个IP数据包由首部和数据两部分组成。
    首部的前一部分是固定长度，共20字节，是所有IP数据报必须具有的。
    在首部的固定部分的后面是一些可选字段，其长度是可变的。
```

![](https://github.com/yaokun123/images/blob/master/github/osi/%E7%BD%91%E7%BB%9C%E5%B1%82.png)