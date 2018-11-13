# JAVA面向对象

## 一、面向对象概念
对于面向过程思想，强调的是过程（动作）

对于面向对象思想，强调的是对象（实体）

### 面向对象的特点
```
1、面向对象就是一种常见的思想，符合人们的思考习惯。
2、面向对象的出现，将复杂的问题简单化。
3、面向对象的出现，让曾经在过程中的执行者，变成了对象中的指挥者。
```

## 二、类与对象的关系
只要明确该事物的属性和行为并定义在类中即可。

对象：其实就是该类事物实实在在存在的个体。

### 类于对象之间的关系
```
类：事物的描述
对象：该事物的实例。在java中通过new来创建。
```

### 示例：
```
class Car{
    int num;
    String color;

    void run(){
        System.out.println(num+"..."+color);
    }
}

class CarDemo{
    public static void main(String[] args){
        //在计算机中创建一个car的实例。通过new关键字。
        Car c = new Car();//c就是一个类类型的引用变量，指向了该类的对象。
        c.num = 4；
        c.color = "red";
        c.run();//要使用对象中的内容，可以通过“对象.成员”的形式来完成调用。
    }
}
```

### 对象的内存体现
![](https://github.com/yaokun123/images/blob/master/github/java/java-object-in-memory.png)


***


![](https://github.com/yaokun123/images/blob/master/github/java/java-object-in-memory-2.png)


***


![](https://github.com/yaokun123/images/blob/master/github/java/java-object-in-memory-3.png)

### 成员变量和局部变量的区别
```
1、成员变量定义在类中，整个类中都可以访问。
   局部变量定义在函数、语句、局部代码块中，只在所属区域有效

2、成员变量存在于堆内存的对象中。
   局部变量存在于栈内存的方法中。

3、成员变量随着对象的创建而存在，随着对象的消失而消失。
   局部变量随着所属区域的执行而存在，随着所属区域的结束而释放。

4、成员变量都有默认初始化值。（堆内存会初始化变量的值）
   局部变量没有默认初始化值。（栈内存不会初始化变量的值）
```
注意：成员变量和局部变量同名时候

###类类型参数
```
public static void show(Car c){//类类型的变量一定指向对象，要不就是null。
    c.num = 3;
    c.color = "black";
    System.out.println(c.num + "..." + c.color);
}
```

###匿名对象
```
匿名对象：没有名字的对象

new Car();//匿名对象，其实就是定义对象的简写格式

new Car().run();//当对象对方法仅进行一次调用的时候，就可以简化成匿名对象。
```
注意：匿名对象可以作为实际参数进行传递。

###基本数据类型参数传递和引用数据类型才参数传递图解

![](https://github.com/yaokun123/images/blob/master/github/java/java-memory-map.png)


## 三、封装
封装：是指隐藏对象的属性和实现细节，仅对外提供公共访问方式

好处：
```
1、将变化隔离
2、便于使用
3、提高重用性
4、提高安全性
```

封装原则：
```
将不需要对外提供的内容都隐藏起来。
把属性都隐藏，提供公共方法对其访问。
```

### 示例：
```
class Person{
    private int age;//私有属性
    public void setAge(int a){
        age = a;
    }

    public void getAge(){
        return age;
    }

    public void speck(){
        System.out.println("age="+age);
    }
}
```

## 四、构造函数

## 五、this关键字

## 六、satic关键字

## 七、单例设计模式