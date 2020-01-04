# Dockerfile的使用


## 一、Dockerfile的基本使用初体验(centos6.9_sshd)
```
mkdir -p /opt/dockerfile/centos6.9_sshd

vim Dockerfile

# Centos6.9-sshdv1.0
# 第一个非注释行必须以FROM开头
FROM centos:6.9
RUN yum install -y openssh-server
RUN /etc/init.d/sshd start && /etc/init.d/sshd stop && echo "123456" | passwd root stdin
CMD ["/usr/sbin/sshd","-D"]
```

> FROM：基础镜像

语法有两种语法
```
方法一：FROM centos:6.9
方法二(更安全)：FROM centos@imageID
```

> RUN：构建镜像过程中运行的命令

```
dockerfile每执行一条语句就会创建一个临时容器，这些临时容器后期可以用以调试。
所以能写在一行就尽量写在一行，避免创建过多的临时容器。多个命令之间用&&连接

RUN也有两种语法：
第一种(常用)：运行bash命令(yum install -y openssh-server)
第二种：[命令,第一个参数,第二个参数,......]
```

> CMD：使用镜像启动容器时默认运行的命令