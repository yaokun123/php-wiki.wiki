# GNS3的一些配置命令

## 一、路由器配置
```
R1#show ip interface brief    //查看路由的IP配置

R1#
R1#configure terminal    //进入配置
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#    //进入配置的提示符

R1(config)#interface f1/0    //进入接口配置
R1(config-if)#    //进入接口配置的提示符

R1(config-if)#ip address 192.168.109.245 255.255.255.0    //为路由器的这个接口配置ip地址和mask

R1(config-if)#no shutdown    //启动

exit    //退出（有层次的退出）
write    //保存
```

## 二、VPCS的配置
```
show ip    //查看ip地址及mask

ip 192.168.109.1 255.255.255.0 192.168.109.254    //ip地址 mask getway
或
ip 192.168.109.1/24 192.168.109.254

save    //保存
```

## 三、 静态路由配置（全局模式下完成）
```
R1#show ip route    //查看路由表

ip route 0.0.0.0 0.0.0.0 202.100.10.2    //添加默认路由

ip route 192.168.10.0 255.255.255.224 202.100.10.1    //添加静态路由
ip route 192.168.20.0 255.255.255.224 202.100.20.2


trace  192.168.20.2    //跟踪路由
```