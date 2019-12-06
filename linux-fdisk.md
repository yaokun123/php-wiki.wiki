# Linux磁盘分区

## 一、系统分区情况
使用fdisk命令查看当前磁盘情况
```
fdisk -l
```

![](https://github.com/yaokun123/images/blob/master/github/linux/fdisk-l.png)

## 二、建立分区
可以看到，磁盘/dev/sdb没有使用，现在尝试用fdisk在没有使用的磁盘/dev/sdb上进行分区，先查看分区情况，然后建立一个100M大小的初级分区，将分区表写入磁盘并退出
```
# fdisk /dev/sdb
......
```

![](https://github.com/yaokun123/images/blob/master/github/linux/fdisk-n.png)

## 三、格式化分区
磁盘多了个sdb1分区。仅进行分区，分区后的空间并不能使用，需要使用mkfs格式化分区sdb1:
```
mkfs.ext4 /dev/sdb1
......
```

![](https://github.com/yaokun123/images/blob/master/github/linux/mkfs.ext4.png)

## 四、挂载分区
建立一个/test目录，将sdb1挂载上去
```
#mount /dev/sdb1 /test
```

## 五、查看奋武挂载情况
```
# df
......
```