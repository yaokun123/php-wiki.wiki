## 一、交换机相关命令
```
switch>enable    //进入特权模式
switch#show mac-address-table
```

## 二、交换机端口安全-控制连接计算机数量
```
switch#config terminal
switch(config)#interface fastEthernet 0/1    //设置0/1接口
switch(config-if)#switchport mode access    //access表示是接计算机的
switch(config-if)#switchport port-security    //添加安全
switch(config-if)#switchport port-security violation shutdown    //如果违反安全策略就关掉接口
switch(config-if)#switchport port-security maximum 2    //设置最多连接数量

//交换机打开违反安全策略的接口先shutdown再no shutdown
switch(config-if)#shutdown
switch(config-if)#no shutdown
```


## 三、交换机端口安全-绑定mac地址
```

```