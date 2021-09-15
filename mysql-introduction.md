# mysql 入门指南

## 1、小白眼中的 MySQL

首先，对于我们来说，MySQL 是个啥？我们从一个最简单的例子来回顾一下。

![](https://github.com/yaokun123/images/blob/master/github/mysql/mysql-introduce-1.png)

这可能就是最开始大家认知中的 MySQL。那 MySQL 中是怎么处理这个查询语句的呢？换句话说，它是如何感知到这串字符串是一个查询语句的？它是如何感知到该去哪张表中取数据？它是如何感知到该如何取数据？

到目前为止，都不知道。接下来我们一步一补来进行解析。

## 2、连接池

首先，要去 MySQL 执行命令，肯定是需要连接上 MySQL 服务器的，就像我们通过「用户名」和「密码」登陆网站一样。所以，我们首先要认识的就是连接池。

![](https://github.com/yaokun123/images/blob/master/github/mysql/mysql-introduce-2.png)

这种池化技术的作用很明显，复用连接，避免频繁的销毁、创建线程所带来的开销。除此之外，在这一层还可以根据你的账号密码对用户的合法性、用户的权限进行校验。

每一个连接都对应一个线程，「服务器」 和 「MySQL」 都一样，服务器的一个线程从服务器的连接池中取出一个连接，发起查询语句。MySQL 服务器的线程从连接池中取出一个线程，继续后续的流程。

那么后面的流程是啥呢？当然是分析 SQL 语句了。

## 3、分析器

很明显，MySQL 肯定得知道这个 SQL 是不是个合法的 SQL 语句，以及 SQL 语句到底要干啥？

```
就好像有个哥们疯狂的敲你家门，门打开了，下一步是干嘛？肯定得问他是谁？来干嘛？
```

所以，下一步就是要将 SQL 进行解析。解析完成之后，我们就知道当前的 SQL 是否符合语法，它到底要干嘛，是要查询数据？还是要更新数据？还是要删除数据？

![](https://github.com/yaokun123/images/blob/master/github/mysql/mysql-introduce-3.png)

很简单，我们肉眼能能明显看出来一条 SQL 语句是要干嘛。但电脑不是人脑，我们得让电脑也能看懂这条 SQL 语句，才能帮我们去做后面的事。

知道了这个 SQL 语言要干嘛之后，是不是就可以开始执行操作了呢？

并不是

## 4、优化器

MySQL 除了要知道这条 SQL 要干嘛，在执行之前，还得决定怎么干，怎么干是最优解。

![](https://github.com/yaokun123/images/blob/master/github/mysql/mysql-introduce-4.png)

## 5、执行器

执行器会掉用底层存储引擎的接口，来真正的执行 SQL 语句，在这里的例子就是查询操作。

![](https://github.com/yaokun123/images/blob/master/github/mysql/mysql-introduce-5.png)

至此，MySQL 这个黑盒子已经被我们一步一步的揭开了面纱。但是在揭开最后一片面纱的时候，我们又发现了新的黑盒子。那就是存储引擎。

我们到目前为止，就只知道它的名字，至于其如何存储数据，如何查询数据，一概不知。

## 6、存储引擎

MySQL 的存储引擎有很多的种类，分别适用于不同的场景。大家可以这么理解，存储引擎就是一个执行数据操作的接口（Interface），而底层的具体实现有很多类。

```
InnoDB、MyISAM、Memory、CSV、Archive、Blackhole、Merge、Federated、Example
```

用的最广泛的，就是 InnoDB 了。打从 MySQL 5.5 之后，InnoDB 就是 MySQL 默认的存储引擎了。

存储引擎可以分为两部分：内存 和 磁盘

![](https://github.com/yaokun123/images/blob/master/github/mysql/mysql-introduce-6.png)

所以，从宏观上来说，MySQL 就是把数据在缓存在内存中，鼓捣鼓捣，然后在某些时候刷入磁盘中去，就这么回事。

接下来，就让我们深入存储引擎 InnoDB 的底层原理中相当重要的一部分——内存架构。

简单来说，InnoDB 的内存由以下两部分组成：Buffer Pool 和 Log Buffer

![](https://github.com/yaokun123/images/blob/master/github/mysql/mysql-introduce-7.png)

从上面画的图就能够看出，Buffer Pool 是 InnoDB 中非常重要的一部分，MySQL 之所以这么快其中一个重要的原因就是其数据都存在内存中，而这个内存就是 Buffer Pool。

## 7、Buffer Pool

