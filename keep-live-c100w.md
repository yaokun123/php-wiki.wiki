# 如何做到单机百万长连接

## 一、too many open files问题解决
linux下一切皆文件，包括socket

> 1、ulimit -n 单个用户能打开的文件上线
```
1、ulimit -n：查看当前设置。
2、ulimit -n 1000000：进行临时性设置。
3、要想永久生效，你可以修改/etc/security/limits.conf文件，增加下面的行：
*         hard    nofile      1000000
*         soft    nofile      1000000
root      hard    nofile      1000000
root      soft    nofile      1000000

hard limit不能大于/proc/sys/fs/nr_open，因此有时你也需要修改nr_open的值
```

> 2、fs.nr_open 单个进程上可打开的文件数
```
1、临时性设置：执行echo 2000000 > /proc/sys/fs/nr_open
2、永久设置：修改/etc/sysctl.conf文件，增加fs.nr_open = 2000000
```

> 3、fs.file-max 整个系统上可打开的最大文件数
```
1、临时性设置：echo 1000000 > /proc/sys/fs/file-max
2、永久设置：修改/etc/sysctl.conf文件，增加fs.file-max = 1000000
```

> 4、查看当前系统使用的打开文件描述符数，可以使用下面的命令：
```
cat /proc/sys/fs/file-nr

10208	0	1582530

其中第一个数表示当前系统已分配使用的打开文件描述符数
第二个数为分配后已释放的（目前已不再使用）
第三个数等于file-max。
```

## 二、Cannot assign requested address问题解决