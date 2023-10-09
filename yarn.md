# YARN
- 于2012年引入的组件，用于管理集群中的计算资源并在这些资源上调度用户应用

- Apache Hadoop YARN 是开源 Hadoop 分布式处理框架中的资源管理和作业调度技术。作为 Apache Hadoop 的核心组件之一，YARN 负责将系统资源分配给在 Hadoop 集群中运行的各种应用程序，并调度要在不同集群节点上执行的任务。

## 一、架构

![](https://github.com/yaokun123/images/blob/master/github/hadoop/hd-yarn.png)

```

```

## 二、角色

### 1.1、ResourceManager(RM)

```
1、处理客户端请求

2、监控NodeManager

3、启动或者监控ApplicationMaster

4、资源的分配与调度
```

### 1.2、NodeManager（NM）

```
1、管理单个节点上的资源

2、处理来自ResourceManager的命令

3、处理来自ApplicationMaster的命令
```

### 1.3、ApplicationMaster（AM）

```
1、负责数据的切分

2、为应用程序申请资源并分配给内部的任务

3、任务的监控与容错
```

### 1.4、Container

```
Container是Yarn中的资源抽象，它封装了某个节点上的多维度资源，包括：内存、CPU、磁盘、网络等。
```