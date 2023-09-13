# 使用pyspark shell进行交互式分析

在进行数据分析的时候，通常需要进行交互式数据探索和数据分析。为此，PySpark提供了一个交互式的工具pyspark shell。通过Spark Shell，用户可以和PySpark进行实时交互，以进行数据探索、数据清洗和整理以及交互式数据分析等工作。

pyspark shell命令格式如下所示：
```
$ ./bin/pyspark [options]
```

要查看完整的参数选项列表，可以执行“pyspark --help”命令，如下：
```
$ pyspark --help
```

## 一、运行模式--master
Spark/PySpark的运行模式取决于传递给SparkContext的Master URL的值。参数选项“--master”表示当前的pyspark shell要连接到哪个master（即告诉Spark/PySpark使用哪种集群类型）。

如果是local[*]，就是使用本地模式启动pyspark shell，其中，中括号内的星号(*)表示需要使用几个CPU核，也就是启动几个线程模拟Spark集群。如果不指定，则默认为local。

当运行pyspark shell命令时，像下面这样定义这个参数：
```
$ pyspark --master 
```

根据所使用的集群的类型而变化。Master URL（即--master参数）的值如下表所示
![](https://github.com/yaokun123/images/blob/master/github/spark/spark_mode.png)

