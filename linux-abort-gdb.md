## 一、启动gdb
```
> gdb                         //直接调试
> gdb php                     //启动gdb调试指定程序app
> gdb -p PID                  //启动gdb调试指定进程ID号
> gdb -tui                    //启动gdb，并且分屏显示源代码
      //也可以进入gdb后键入layout命令来实现分屏展示源代码(展示源代码时候有点bug)
      //也可以进入gdb后使用快捷键ctrl+x+a来实现分屏展示源代码(效果跟layout一样)
      //推荐使用-tui
```


```
set print pretty on          // GDB提供了格式化输出显示结构体的选项,这个选项的默认是关闭的
```