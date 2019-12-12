# IGMP[Internet Group Management Protocol]

## 一、简介
IGMP(Internet Group Management Protocol)互联网组管理协议是TCP/IP 协议族中负责IP组播成员管理的协议，用来在IP主机和与其直接相邻的组播路由器之间建立、维护组播组成员关系。

到目前为止，IGMP 有三个版本：

* IGMPv1(由RFC 1112 定义)
* IGMPv2(由RFC 2236 定义)
* IGMPv3(由RFC 3376 定义)

```
配置在路由器上，周期性的扫描，查看本网段中有没有绑定组播地址
```