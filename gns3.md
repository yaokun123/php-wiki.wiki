# GNS3的一些配置命令

## 一、路由器配置
```
//这里是Cisco packet tracer的配置

//为路由器配置ip地址和子掩网码（快速以太网接口 和 广域网接口）
Route>enable    //进入路由器配置的特权模式
Route#config terminal    //配置终端
Route(config)#interface fastEthernet 0/0    //配置快速以太网接口0/0
Route(config-if)#no shutdown    //打开快速以太网接口0/0
Route(config-if)#ip address 10.0.0.1 255.0.0.0    //为快速以太网接口0/0配置ip地址和子掩网码
Route(config-if)#exit    //退出快速以太网接口0/0的配置
Route(config)#interface serial 2/0    //配置广域网接口2/0
Route(config-if)#no shutdown    //打开广域网接口2/0
Route(config-if)#clock rate 64000    //为广域网接口2/0配置时钟频率64k，只需要配置一端即可
Route(config-if)#ip address 11.0.0.1 255.0.0.0    //为广域网接口2/0配置ip地址和子掩网码

//配置路由器的静态路由表，让路由器知道去目标网段怎么走
Route>enable    //进入路由器配置的特权模式
Route#show ip route    //查看路由器的路由表
Route#config terminal    //配置终端
Route(config)#ip route 12.0.0.0(目标网段) 255.255.0.0(目标网段的子掩网码) 11.0.0.2(去目标网段下一跳给谁)    //设置静态路由
Route(config)#no ip route 12.0.0.0(目标网段) 255.255.0.0(目标网段的子掩网码)    //删除一个静态路由

//配置路由器使用RIP协议（动态路由）
Route>enable    //进入路由器配置的特权模式
Route#route rip    //使用rip协议
Route#network 192.168.0.0    //路由器直连的几个网段
Route#network 192.168.1.0
Route#network 192.168.2.0
```

***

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