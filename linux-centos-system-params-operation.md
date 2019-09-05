# Centos系统参数优化

## 一、内核相关参数(/etc/sysctl.conf)
```
1、net.core.somaxconn=65535
2、net.core.netdev_max_backlog=65535
3、net.ipv4.tcp_max_syn_backlog=65535
4、net.ipv4.tcp_fin_timeout=10
5、net.ipv4.tcp_tw_reuse=1
6、net.ipv4.tcp_tw_recycle=1

7、net.core.wmem_default=87380
8、net.core.wmem_max=16777216
9、net.core.rmem_default=97380
10、net.core.rmem_max=16777216

11、net.ipv4.tcp_keepalive_time=120
12、net.ipv4.tcp_keepalive_intvl=30
13、net.ipv4.tcp_keepalive_probes=3

kernel.shmmax=4294967295
vm.swappiness=0
```