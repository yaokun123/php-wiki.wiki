# perf 的使用

## 一、Perf的原理
Perf是内置于Linux内核源码树中的性能剖析(profiling)工具。它基于**事件采样**原理，以性能事件为基础，支持针对处理器相关性能指标与操作系统相关性能指标的性能剖析。常用于性能瓶颈的查找与热点代码的定位。通过它，应用程序可以利用 PMU，tracepoint 和内核中的特殊计数器来进行性能统计。使用 perf可以分析程序运行期间发生的硬件事件，比如 cache miss等；也可以分析软件事件，比如 page fault 和进程切换。

```
上述部分名词介绍：
1、PMU：性能监控单元(Performance Monitor Unit), CPU提供的一个性能监视单元，用于统计CPU性能数据；
2、Tracepoint：散落在内核源代码中的一些 hook，它们可以在特定的代码被运行到时被触发，这一特性可以被各种 trace/debug 工具所使用
3、内核运行状态计数，例如:  1) 进程切换   2) Page fault   3) 中断计数
````

## 二、Perf命令
_注意：有些命令必须在root用户下才可以执行，或起作用。_

```
1、perf help                // 查看帮助文档，即可用指令
2、perf version            // 查看perf当前版本
3、perf list               // 列出所有能够触发perf采样点的事件
4、perf top                // 实时的观察下CPU时间的花费情况
5、perf stat               // 启动应用程序并分析该程序完整生命周期的性能状况。虽然perf top也可以指定pid，但是对于perf top而言必须先启动应用才能查看信息。
                          // perf stat能够运行指令，并且能完整统计应用整个生命周期的信息。
6、perf record            // 收集采样信息，并将其记录在一个文档里(默认是perf.data)，随后可用于perf report对数据文件进行分析。
                          // -F 99 -p 13204 -g -- sleep 30
                          // -F 99表示每秒99次，-p 13204是进程号，即对哪个进程进行分析，-g表示记录调用栈，sleep 30则是持续30秒
7、perf report            // 读取perf record创建的文件，并给出热点分析结果
```


参数
```
-e record指定PMU事件
    --filter  event事件过滤器
-a  录取所有CPU的事件
-p  录取指定pid进程的事件
-o  指定录取保存数据的文件名
-g  使能函数调用图功能
-C 录取指定CPU的事件
```
