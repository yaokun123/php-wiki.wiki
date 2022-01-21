# 系统管理及IPC资源管理

## 一、系统管理

> 1.1、查看linux系统版本
```
uname -a
Linux crm.test.pingansec.com 3.10.0-327.18.2.el7.x86_64 #1 SMP Thu May 12 11:03:55 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux
3.10为linux内核版本

cat /etc/redhat-release
CentOS Linux release 7.2.1511 (Core)
7.2.1511为linux版本
```

> 1.2、查询硬件信息
```
1、查看cpu的使用情况：     sar -u 5 10
2、查询cpu信息：          cat /proc/cpuinfo
3、查看cpu核的个数：       cat /proc/cpuinfo |grep processor |wc -l

4、查看内存信息：          cat /proc/meminfo
5、显示内存page(Kb)       pagesize

6、显示架构：              arch
```