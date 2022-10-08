> 1、php.ini
```
1、max_execution_time = 30
每个脚本最大可执行时间，cli模式下为0。计算的是cpu占用时间，sleep(),system(),和数据库操作都不计算。

```

> 2、fpm.conf
```
request_terminate_timeout = 60s
执行一个请求的超时时间，在这之后worker进程将被终止。计算的是worker进程的工作时间
```