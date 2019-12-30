# Docker镜像基础管理

## 一、Docker的安装
```
Docker安装：(Centos 6.x)
[root@localhost ~]# yum install epel-release
[root@localhost ~]# yum install docker-io
[root@localhost ~]# service docker start
[root@localhost ~]# docker version    //输入docker version 验证安装是否成功


Docker安装：(Centos 7.x
最新版的Docker需要64位CentOS 7系统，并且分社区版（CE）和企业版（EE），一般选择免费的社区版即可

1.卸载旧版本（如果安装了的话）
[root@localhost ~]# yum remove docker docker-common docker-selinux docker-engine
2.安装
    ->最简单的安装方式是直接 yum install：
[root@localhost ~]# yum install docker

    ->如果想要安装最新的稳定版，可以使用下面的安装方式：
[root@localhost software]# wget https://download.docker.com/linux/centos/7/x86_64/stable/Packages/docker-ce-17.06.2.ce-1.el7.centos.x86_64.rpm
[root@localhost software]# ls
docker-ce-17.06.2.ce-1.el7.centos.x86_64.rpm
[root@localhost software]# yum install docker-ce-17.06.2.ce-1.el7.centos.x86_64.rpm
```

## 二、启动Docker服务
```
[root@localhost software]# systemctl start docker
[root@localhost software]# ps -aux | grep docker
可以看到Docker在后台启动了两个守护进程：dockerd 和 docker-containerd
```

## 三、Docker体系结构
![](https://github.com/yaokun123/images/blob/master/github/docker/docker%E4%BD%93%E7%B3%BB%E7%BB%93%E6%9E%84.png)

> Docker的三个基本概念：镜像、容器、仓库

```
镜像（image）：镜像相当于创建容器的一个模具，一个说明书，
容器（container）：而容器就是一个实实在在运行的镜像实例，可以用可执行文件和进程来比喻镜像和容器的关系，
仓库（registry）：而仓库就是用来存放镜像的，相当于git仓库，用来存放不同版本的镜像。
```

## 四、docker命令
```
1、
```