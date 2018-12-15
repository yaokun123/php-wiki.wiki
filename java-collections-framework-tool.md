# 集合框架工具类

## 一、collections

collections：是集合框架的工具类，里面的方法都是静态的。

* Collections排序
```
public static void demo(){
    List<String> list = new ArrayList<String>();

    list.add("abcde");
    list.add("cba");
    list.add("aa");
    list.add("zzz");
    list.add("cba");
    list.add("nbaa");
   
    //对list集合进行指定顺序的排序
    System.out.println(list);
    Collections.sort(list);
    System.out.println(list);

    
    Collections.swap(list,i,j);
}
```

* Collections折半&最值
```
int index Collections.binarySearch(list,"aaa");
String max = Collections.max(list);
String max = Collections.max(list,new ComparatorByLength());
```

* Collections逆序&替换
```
TreeSet<String> ts = new TreeSet<String>(Collections.reverseOrder());
TreeSet<String> ts = new TreeSet<String>(Collections.ComparatorByLength());

Collections.replaceAll(list,"cba","nba");
```

* 将非同步集合转成同步集合的方法
```
Collections.fill(list,"cc");
Collections.shuffle(list);

List list = new ArrayList();//非同步
list = MyCollections.synList(list);//返回一个同步的list
```

## 二、Arrays

Array：是集合框架的工具类，里面的方法都是静态的。

* 将数组转成集合
好处：可以使用集合点方法操作数组中的元素。

注意：数组的长度是固定的，所以对于集合的增删方法是不可以使用的否则会发生UnsupportedOperationException

> 如果数组中的元素是对象，那么转成集合时，直接将数组中的元素作为集合中的元素进行集合存储。

> 如果数组中的元素是基本数值类型，那么会将该数组作为集合中的元素进行存储。
```
Arrays.asList(arr);
```
 
* 集合转成数组

使用的就是Collection接口中的toArray方法

> 集合转成数组：可以对集合中的元素操作的方法进行限定，不允许对齐进行增删。
```
List<String> list = new ArrayList<String>();
list.add("abc1");
list.add("abc2");
list.add("abc3");

//toArray方法需要传入一个指定类型的数组。
//长度该如何定义呢？？
//如果长度小于集合的size，那么该方法会创建一个同类型并和集合相同size的数组
//如果长度大于集合的size，那么该方法就会使用指定的数组，存储集合中的元素，其他位置默认为null
//所以建议，最后长度就指定为集合的size
String[] arr = list.toArray(new String[2]);
```