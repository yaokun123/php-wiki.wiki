## 一、class 和 object关键词
```
class:
1、类里，裸露的代码是默认构造中的。有默认构造
2、个性化构造！！
3、类名构造器中的参数就是类的成员属性，且默认是val（常量）类型，且默认是private
4、只有在类名构造其中的参数可以设置成var（变量），其他方法函数中的参数都是val（常量）类型的，且不允许设置成var类型

object：
1、约等于  static  单例对象
2、单例  new    scala的编译器很人性化   让你人少写了很多代码
```

## 二、循环
```
// if
    var a=0
    if(a <= 0){
      println(s"$a<0")
    }else{
      println(s"$a>=0")
    }

// while
    var  aa=0
    while(aa <10){
      println(aa)
      aa=aa+1
    }

// for
//    for(i=0;i<10;i++)
//    for( P x : xs)

    val seqs = 1 until  10
    println(seqs)

    //循环逻辑，业务逻辑
    for( i <-  seqs if(i%2==0)){
      println(i)
    }

    // 双重循环-九九乘法表
    var num = 0
    for(i <- 1 to 9;j <- 1 to 9 if(j<=i)){
      num+=1
        if(j<=i) print(s"$i * $j = ${i*j}\t")
        if(j == i ) println()
    }
    println(num)


    // 迭代器
    val seqss: immutable.IndexedSeq[Int] = for ( i <- 1 to 10) yield {
      var x = 8
      i + x
    }
    println(seqss)
    for(i <-seqss){
      println(i)
    }
```