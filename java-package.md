# JAVA面向对象-包

## 一、包的特点

* 1、对类文件进行分类管理

* 2、给类提供多层命名空间

* 3、写在程序文件的第一行

* 4、类名的全称是 包名.类名

* 5、包也是一种封装形式  

## 二、如何创建一个包
```
package mypack;//定义包使用关键字package
class PackageDemo{
    public static void main(String[] args){
        System.out.println("Hello Package");
    }
}
``` 
> 注意：编译之后需要执行    java package.PackageDemo

> 编译(自动创建文件夹)： javac -d . PackageDemo.java

> 包在程序中是用package关键字表示，在文件中是以目录的形式表示的。 

> 可以创建多级包（不建议写太多级包）  

## 三、包与包之间的访问
                           