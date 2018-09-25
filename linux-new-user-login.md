# Linux新加用户不能登录

## 一、编辑/etc/ssh/sshd_config文件
```
vi /etc/ssh/sshd_config
```

## 二、找到AllowUsers，并将用户名追加到后面(用空格隔开)

## 三、重启ssh服务
```
service sshd restart
```