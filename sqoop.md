# sqoop

## 一、概述
Sqoop是apache旗下的一款 ”Hadoop和关系数据库之间传输数据”的工具
> 导入数据：将MySQL，Oracle导入数据到Hadoop的HDFS、HIVE、HBASE等数据存储系统

> 导出数据：从Hadoop的文件系统中导出数据到关系数据库

![](https://github.com/yaokun123/images/blob/master/github/spark/sqoop-export-in-out.png)

## 二、Sqoop的工作机制
> 将导入和导出的命令翻译成MapReduce程序实现

> 在翻译出的MapReduce中主要是针对Inputformat和outputformat进行定制

