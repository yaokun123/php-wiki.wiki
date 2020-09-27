# Linux-exec

```
1、exec 9 <> /dev/tcp/www.baidu.com/80

9：文件描述符
<>：输入输出
/dev/tcp/www.baidu.com/80：一切皆文件

2、echo -e "GET /HTTP/1.0\n" 1>&9
3、cat 0<&9
```