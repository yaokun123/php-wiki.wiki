# 继承

## 一、继承的概述
### 继承的好处
```
1、提高了代码的复用性
2、让类与类之间产生了关系，给第三个特征多态提供了前提。
```

### 多重继承问题
```
java中支持单继承，不直接支持多继承，但对C++中多继承机制进行了改良。

单继承：一个子类只能有一个直接父类。
多继承：一个子类可以有多个直接父类（java中不允许，进行改良-》多重继承）
      不直接支持是因为多个父类中有相同的成员时，会产生调用不确定性。
```

## 二、继承的特点
在子父类中，成员的特点体现
* 成员变量
```
当本类的成员变量和局部变量同名时，用this区分
当子父类中的成员变量同名时，用super区分父类

this代表一个本类对象的引用
super代表一个父类空间
```
* 成员函数

* 构造函数

### 子父类中的成员变量内存图解
![](https://github.com/yaokun123/images/blob/master/github/java/java-extends-memory.png)

![](https://github.com/yaokun123/images/blob/master/github/java/java-exyends-memory.png)
## 三、super关键字

## 四、函数覆盖

## 五、子类的实例化过程

## 六、final关键字
