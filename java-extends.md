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
```
当子父类中出现成员函数一模一样（函数名、返回值、参数个数、参数类型）的情况，会运行子类的函数。这种现象，称为覆盖操作。

函数两个特性：
1、重载。同一个类中
2、覆盖。子类中。覆盖也称为重写，覆写。
```
> 注意：

> 子类方法覆盖父类方法时，子类全县必须要大于等于父类的权限。

> 静态只能覆盖静态，或被静态覆盖。

* 构造函数
```
子父类的构造函数特点：

在子类构造对象时候，发现，访问子类构造函数时，父类也就运行了。
原因是：在子类构造函数中第一行有一个默认的隐式语句。super()
```
> 注意：

> 子类的实例化过程：子类中所有的构造函数默认都会访问父类中的空参数的构造函数。
> super语句必须要定义在子类构造函数的第一行。因为父类的初始化动作要先完成。

> 为什么子类实例化的时候要访问父类中的构造函数呢？

> 那是因为子类继承了父类，获取到了父类中内容（属性），所以在使用父类内容之前
要先看父类是如何对自己初始化的。

> 所以子类在构造对象时，必须访问父类中的构造函数，
为了完成这个必须的动作，就在子类中的构造函数中加了super()语句。

> 如果父类中没有定义空参数构造函数，那么子类的构造函数必须用super明确要调用父类中哪个构造函数。

> 父类中哪个构造函数，同时再累构造函数中如果使用this调用了本类构造函数时，那么super就没有了。
因为super和this都只能定义第一行，所以只能有一个。但是可以保证的是，子类中肯定会有其他的构造函数
访问父类的构造函数。

示例代码
```
class Fu{
    Fu(){
        System.out.println("Fu run");
    }
}

class Zi{
    Zi(){
        //这里有一个隐式语句，调用的就是父类中的空参数的构造函数。
        //如果父类中没有空参数的构造函数，则会报错。
        //super()
        System.out.println("Zi run");
    }
}

class ExtendsDemo{
    public function void main(){
        new Zi();
    }
}
```

### 子父类中的成员变量内存图解
![](https://github.com/yaokun123/images/blob/master/github/java/java-extends-memory.png)

![](https://github.com/yaokun123/images/blob/master/github/java/java-exyends-memory.png)

### 子父类中的构造函数-子类的实例化过程图解
```
class Fu{
    Fu(){
        super();
        show();
        return;
    }
    void show(){
        System.out.println("fu show");
    }
}

class Zi extends Fu{
    int num = 8;
    Zi(){
        super();
        //-->通过super初始化父类内容时，子类的成员变量并未显示初始化。等super()父类初始化完毕后
        //才进行子类成员变量的显示初始化。
        System.out.println("zi cons run...."+num);
        return;
    }

    void show(){
 
        System.out.println("zi show..."+num);
    }
}

class ExtendsDemo{
    public static void main(String[] args){
        
    }
}
```

![](https://github.com/yaokun123/images/blob/master/github/java/java-)
## 三、final关键字
