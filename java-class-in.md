# 内部类

## 一、内部类的定义
将一个类定义在另一个类的里面，对里面那个类就称为内部类（内置类、嵌套类）
```
class Outer{
    private int num = 3;
    class Inner{//内部类
        void show(){
            System.out.println("inner show"+num);
        }
    }

    public void method(){
        Inner in = new Inner();
        in.show();
    }
}

class InnerClassDemo{
    public static void main(){
        
    }
}
```

编译成功会生成3个字节码文件
> InnerClassDemo.class

> Outer.class

> Outer$Inner.class

> 注意：内部类与外部类用$符号链接。

## 二、内部类的访问特点
```
1、内部类可以直接访问外部类中的成员，包括私有成员。

2、而外部类要访问内部类中的成员必须要建立内部类对象。
```

## 三、内部类修饰符
内部类定义在一个类的成员位置上，那么内部类就可以用修饰符修饰。
```
class InnerClassDemo{
    public static void main(){
        //直接访问外部类中的内部类中的成员
        //格式如下：
        Outer.Inner in = new Outer().new Inner();
        in.show();
    }
}
```