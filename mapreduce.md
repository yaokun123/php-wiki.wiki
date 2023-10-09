# Mapreduce
- 用于处理超大数据集计算的MapReduce编程模型的实现。

- map 和 reduce是一种阻塞关系

![](https://raw.githubusercontent.com/yaokun123/images/master/github/hadoop/hd-mr.webp)

## 一、map - 单条记录加工和处理

在进行海量数据处理时，外存文件数据I/O访问会成为一个制约系统性能的瓶颈，因此，Hadoop的Map过程实现的一个重要原则就是：计算靠近数据，这里主要指两个方面
> 代码靠近数据：原则：本地化数据处理（locality），即一个计算节点尽可能处理本地磁盘上所存储的数据；尽量选择数据所在DataNode启动Map任务；这样可以减少数据通信，提高计算效率

> 数据靠近代码：当本地没有数据处理时，尽可能从同一机架或最近其他节点传输数据进行处理（host选择算法）。

### 1.1、输入

map task只读取split分片，split与block（hdfs的最小存储单位，默认为128MB）可能是一对一也能是一对多，但是对于一个split只会对应一个文件的一个block或多个block，不允许一个split对应多个文件的多个block；

这里切分和输入数据的时会涉及到InputFormat的文件切分算法和host选择算法。
```
文件切分算法：
splitSize=max{minSize, min{gogalSize,blockSize}}

goalSize： 它是根据用户期望的InputSplit数目计算出来的，即totalSize/numSplits。其中，totalSize为文件的总大小；numSplits为用户设定的Map Task个数，默认情况下是1；

minSize：InputSplit的最小值，由配置参数mapred.min.split.size确定，默认是1；

blockSize：文件在hdfs中存储的block大小，不同文件可能不同，默认是128MB。
```


## 二、reduce - 按组，多条记录加工处理

## 三、实现 - 框架

### 3.1、计算向数据移动
hdfs暴露数据的位置。
> 资源管理
> 任务调度

### 3.2、角色
> 1、JobTracker
```
1、资源管理
2、任务调度
```

> 2、TaskTracker
```
1、任务管理（与DN在同台机器上）
2、资源汇报
```

> 3、CLI
```
1、会根据每次的计算数据，咨询NN元数据(block) -》算：split得到一个切片的【清单】
 - map的数量就有了
 - split是逻辑的，block是物理的。offset和block有映射关系
 - block身上有offset、location
 - 结果：split包含偏移量、以及split对应的map任务应该移动到哪些节点。
 - 可以支持计算向数据移动。

2、生成计算程序未来运行时的相关配置（xml）

3、未来的移动应该相对可靠
 - cli会将jar、split清单、配置xml 上传到hdfs的目录中

4、cli会调用JobTracker，通知到启动一个计算程序了，并且告知文件都放在了hdfs的哪些地方。
```