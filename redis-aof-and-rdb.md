# aof恢复与rdb服务器迁移

## 一、不小心flushall或flushdb了怎么办？？？
```
只有aof还不够。
因为如果发生重写，aof文件里就什么都没有了。
所以要及时shutdown nosave,防止aof重写！！！
然后将aof文件末尾的flushdb命令删掉
重新启动服务器。
```

## 二、cp dump.rdb文件
```
在redis进程运行时，rdb处于打开状态
复制的文件，占据同样的句柄
```