# java 泛型

java的泛型是JDK1.5以后出现的安全机制
```
public static void main(){
    ArrayList al = new ArrayList();
    //ArrayList<String> al2 = new ArrayList<String>();

    al.add("abc1");
    al.add("abc2");
    al.add(4);

    Iterator it = al.iterator();
    //Iterator<String> it = al.iterator();


    while(it.hasNext()){
        String str = (String)it.next();//强转数值类型的会有问题
        //String str = it.next();
        System.out.println(str);
    }
}
```

## 一、泛型出现的原因

## 二、泛型出现的好处
```
1、将运行时的问题ClassCastException转到了编译时期
2、避免了强制转换的麻烦
```
> 泛型技术是给编译器使用的技术，用于编译时期。确保类型的安全

> 运行是，会将泛型去掉，生成的class文件中是不带泛型的，这个称为泛型的擦除（为了兼容运行的类加载器）

## 三、泛型什么时候使用
当操作的引用数据类型不确定的时候，就用<>。将要操作的引用数据类型传入即可
其实<>就是一个用于接受具体引用数据类型的参数范围。

在程序中，只要用到了带有<>的类或者接口，就要明确传入的具体引用数据类型

## 四、泛型接口
将泛型定义在接口上
```
interface Inter<T>{
    public void show(T t);
}

class Intermpl implements Inter<String>{
    public void show(String str){
        
    }
}

class Intermpl1<Q> implements Inter<Q>{
    public void show(Q q){
        
    }
}

```