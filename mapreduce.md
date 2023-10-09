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

### 1.2、Partition

作用：将map的结果发送到相应的reduce端，总的partition的数目等于reducer的数量。

### 1.3、spill（溢写）：sort & combiner

把内存缓冲区中的数据写入到本地磁盘，在写入本地磁盘时先按照partition、再按照key进行排序（quick sort）；

内存缓冲区默认大小限制为100MB，它有个溢写比例（spill.percent），默认为0.8，当缓冲区的数据达到阈值时，溢写线程就会启动，先锁定这80MB的内存，执行溢写过程，maptask的输出结果还可以往剩下的20MB内存中写，互不影响。然后再重新利用这块缓冲区，因此Map的内存缓冲区又叫做环形缓冲区。

在将数据写入磁盘之前，先要对要写入磁盘的数据进行一次排序操作，先按<key,value,partition>中的partition分区号排序，然后再按key排序，这个就是sort操作，最后溢出的小文件是分区的，且同一个分区内是保证key有序的。

### 1.4、combine

执行combine操作要求开发者必须在程序中设置了combine（程序中通过job.setCombinerClass(myCombine.class)自定义combine操作）。

程序中有两个阶段可能会执行combine操作：
```
1、map输出数据根据分区排序完成后，在写入文件之前会执行一次combine操作（前提是作业中设置了这个操作）；

2、如果map输出比较大，溢出文件个数大于3（此值可以通过属性min.num.spills.for.combine配置）时，在merge的过程（多个spill文件合并为一个大文件）中还会执行combine操作；
```

注意事项：不是每种作业都可以做combine操作的，只有满足以下条件才可以：像求和就可以做combine、而求平均数就不能做combine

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