# Mapreduce
- 用于处理超大数据集计算的MapReduce编程模型的实现。

![](https://raw.githubusercontent.com/yaokun123/images/master/github/hadoop/hd-mr.webp)

## 一、map

在进行海量数据处理时，外存文件数据I/O访问会成为一个制约系统性能的瓶颈，因此，Hadoop的Map过程实现的一个重要原则就是：计算靠近数据，这里主要指两个方面
> 代码靠近数据：原则：本地化数据处理（locality），即一个计算节点尽可能处理本地磁盘上所存储的数据；尽量选择数据所在DataNode启动Map任务；这样可以减少数据通信，提高计算效率

> 数据靠近代码：当本地没有数据处理时，尽可能从同一机架或最近其他节点传输数据进行处理（host选择算法）。

### 1.1、输入

map task只读取split分片，split与block（hdfs的最小存储单位，默认为128MB）可能是一对一也能是一对多，但是对于一个split只会对应一个文件的一个block或多个block，不允许一个split对应多个文件的多个block；

这里切分和输入数据的时会涉及到InputFormat的文件切分算法和host选择算法。
```

```


## 二、reduce