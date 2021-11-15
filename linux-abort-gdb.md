## 一、启动gdb
```
> gdb                         //直接调试
> gdb php                     //启动gdb调试指定程序app
> gdb -p PID                  //启动gdb调试指定进程ID号
> gdb -tui                    //启动gdb，并且分屏显示源代码
```


```
set print pretty on          // GDB提供了格式化输出显示结构体的选项,这个选项的默认是关闭的
```