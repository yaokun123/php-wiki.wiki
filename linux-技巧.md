# 

## 一、Linux新加用户不能登录

```
编辑/etc/ssh/sshd_config文件
找到AllowUsers，并将用户名追加到后面(用空格隔开)
重启ssh服务：service sshd restart
```

## 二、