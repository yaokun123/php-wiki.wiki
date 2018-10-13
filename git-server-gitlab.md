# gitlab环境搭建

## 一、首先安装依赖软件
```
yum -y install policycoreutils openssh-server openssh-clients postfix
```

## 二、设置postfix开机自启，并启动，postfix支持gitlab发信功能
```
systemctl enable postfix && systemctl start postfix
```

## 三、下载gitlab安装包，然后安装
```
wget https://mirrors.tuna.tsinghua.edu.cn/gitlab-ce/yum/el7/gitlab-ce-8.0.0-ce.0.el7.x86_64.rpm
```

```
rpm -i gitlab-ce-8.0.0-ce.0.el7.x86_64.rpm
```
## 四、修改gitlab配置文件指定服务器IP和自定义端口
```
vim  /etc/gitlab/gitlab.rb
```

```
external_url 'http://ip或域名:9999'
```
## 五、重置并启动gitlab
```
gitlab-ctl reconfigure
```

```
gitlab-ctl restart
```

## 六、访问gitlab页面
```
如果没有域名，直接输入服务器ip和指定端口进行访问
初始账户: root 密码: 5iveL!fe
第一次登录修改密码
```
详细请访问：
```
http://www.cnblogs.com/wenwei-blog/p/5861450.html
```