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

## 三、封装

## 四、构造函数

## 五、this关键字

## 六、satic关键字

## 七、单例设计模式