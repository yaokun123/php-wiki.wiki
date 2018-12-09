# 集合框架

## 一、集合框架概述

> 为什么出现集合类？

面向对象语言对事物的体现都是以对象的形式，所以为了方便对多个对象的操作，就对对象进行存储，集合就是存储对象最常用的一种方式。

> 数组和集合类同时容器，有何不同

数组虽然也可以存储对象，但长度是固定的，集合长度是可变的。

数组中可以存储基本数据类型，集合中只能存储对象

> 集合类的特点

集合只用于存储对象，集合长度是可变的，集合可以存储不同类型的对象。

## 二、集合框架-体系&共性功能
集合容器因为内部数据结构不同，有多种具体容器。不断向上抽取，就形成了集合框架。

框架的顶层Collection接口：

> Collection的常见方法

* 1、添加
```
boolean add(Object obj);
boolean addAll(Collection coll);
```

* 2、删除
```
boolean remove(Object obj);
boolean removeAll(Collection coll);
void clear();
```

* 3、判断
```
boolean contains(Object obj);
boolean containsAll(Collection coll);
boolean isEmpty();
```

* 4、获取
```
int size();
Iterator iterator();//取出元素的方式，迭代器
```

5、其他
```
boolean retainAll(Collection coll);//取交集
Object[] toArray();//将集合转换成数组
```

> 演示
```
import java.util.Collection;
public class CollectionDemo{

    public static void main(String[] args){
        Collection coll = new ArrayList();
        this.show();
    }

    public static void show(Collection coll){
        //1、新加元素
        coll.add("abc1");
        coll.add("abc2");
        coll.add("abc3");
        System.out.println(coll);

        //2、删除元素
        coll.remove("abc2");
        System.out.println(coll);

        
    }
}
```