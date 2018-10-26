# Linux查看磁盘io

有时我们希望知道到底哪个进程产生了IO，这个时候就需要iotop这个工具了。

## 一、安装
```
yum -y install iotop
```

## 二、命令
> iotop -选项

```
选项
       --version 显示版本号然后退出
       -h, --help 显示帮助然后退出
       -o, --only 只显示正在产生I/O的进程或线程。除了传参，可以在运行过程中按o生效。
       -b, --batch 非交互模式，一般用来记录日志
       -n NUM, --iter=NUM 设置监测的次数，默认无限。在非交互模式下很有用
       -d SEC, --delay=SEC 设置每次监测的间隔，默认1秒，接受非整形数据例如1.1
       -p PID, --pid=PID 指定监测的进程/线程
       -u USER, --user=USER 指定监测某个用户产生的I/O
       -P, --processes 仅显示进程，默认iotop显示所有线程
       -a, --accumulated 显示累积的I/O，而不是带宽
       -k, --kilobytes 使用kB单位，而不是对人友好的单位。在非交互模式下，脚本编程有用。
       -t, --time 加上时间戳，非交互非模式。
       -q, --quiet 禁止头几行，非交互模式。有三种指定方式。
              -q     只在第一次监测时显示列名
              -qq    永远不显示列名。
              -qqq   永远不显示I/O汇总。
```