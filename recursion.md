# 递归和分治思想

## 一、斐波那契数列
> 1 1 2 3 5 8 13 21 34 55 89 144 ......

> 我们可以用数学函数来定义：

```    
       |0，当n = 0
F(n) = |1，当n = 1
       |F(n-1)+F(n-2)，当n>1
```

### 迭代实现斐波那契数列
```
#include<stdio.h>
#include<stdlib.h>

//迭代实现斐波那契数列


//1 1 2 3 5 8 13 21 34 55 89 144 ......

int main(){
    int i;
    int a[40];
    
    a[0] = 0;
    a[1] = 1;
    
    printf("%d %d ",a[0],a[1]);
    
    for(i=2;i<40;i++){
        a[i] = a[i-1] + a[i-2];
        printf("%d ",a[i]);
    }
    
    return 0;
}
```
### 递归实现斐波那契数列
```
#include<stdio.h>
#include<stdlib.h>

//递归实现斐波那契数列


//1 1 2 3 5 8 13 21 34 55 89 144 ......

int fib(int i){
    return i<2 ? i : fib(i-1)+fib(i-2);
}


int main(){
    int i,j;
    printf("请输入斐波那契数列的长度：");
    scanf("%d",&i);
    
    for(j=1;j<=i;j++){
        printf("%d ",fib(j));
    }
    return 0;
}
```
## 二、递归的定义
在高级语言中，函数调用自己和调用其他函数并没有本质的不同。我们把一个直接调用自己或通过一系列的调用语句间接地调用自己的函数，称作递归函数。

不过，写递归程序最怕的就是陷入永不结束的无穷递归中。切记，每个递归定义必须至少有一个条件，当满足这个条件时递归不再进行，即函数不再调用自身而是返回。

比如之前我们的fib函数的条件是i<2。

对比了两种实现斐波那契数列的代码，迭代和递归的区别是：迭代使用的是循环结构，递归使用的是选择结构。

使用递归能使程序的结构更清晰、更简洁、更容易让人理解，从而减少读懂代码的时间。

但大量的递归调用会建立函数的副本，会消耗大量的时间和内存，而迭代则不需要此种付出。

递归函数分为调用和回退阶段，递归的回退顺序是它调用顺序的逆序。

```
void print(){
    char a;
    scanf("%c",&a);

    if(a!='#'){
        print();
    }else{
        printf("%c",a);
    }
}
```

## 三、分治思想
分治思想在算法设计中也是非常常见的，当一个问题规模较大且不易求解的时候，就可以考虑将问题分为几个小的模块，逐一解决。

分治思想和递归算是有亲兄弟关系了，因为采用分治思想处理问题，其各个小模块通常具有与大问题相同的结构，这种特性也使递归技术有了用武之地。

### 折半查找算法的递归实现
折半查找的基本思想是：减小查找序列的长度，分而治之的进行关键字的查找。

折半查找的实现过程是：先确定待查找记录的所在范围，然后逐渐缩小这个范围，直到找到该记录或查找失败（查无该记录）为止。

例如有序列 1 1 2 3 5 8 13 21 34 55 89(该序列包含11个元素，而且关键字也是单调递增)现要求查找关键字key为55的记录。

我们可以设置指针low和high分别指向关键字序列的上界和下界指针mid指向序列的中间为止，即mid=(low+high)/2。

首先将mid所指向的元素与key进行比较，因为我们这里key = 55，大于8，这就说明待查找的关键字一定位于mid和high之间，于是我们执行low = mid+1;mid = (low+high)/2。

然后再将mid所指向的34与key进行比较，任然*mid<key，所以继续执行low = mid +1;mid = (low+high)/2

接下来任然将mid所指向的元素与key进行比较，结果相等，查找成功，返回mid的指针值。

```
#include<stdio.h>
#include<stdlib.h>

int searchMid(int arr[],int i,int low,int height,int mid){
    if(low > height){
        return -1;
    }
    
    if(arr[mid] == i){
        return mid;
    }
    if(arr[mid] > i){
        height = mid - 1;
        mid = (low+height)/2;
        return searchMid(arr,i,low,height,mid);
    }
    if(arr[mid] < i){
        low = mid +1;
        mid = (low+height)/2;
        return searchMid(arr,i,low,height,mid);
    }
    
}

int main(){
    int arr[11] = {1,1,2,3,5,8,13,21,34,55,89};
    int low = 0;
    int height = sizeof(arr)/sizeof(arr[0])-1;
    int mid  = (low+height)/2;
    
    int i;
    printf("请输入需要查询的数字：");
    scanf("%d",&i);
    
    int loc = searchMid(arr,i,low,height,mid);
    
    printf("%d",loc);
    return 0;
}
```


## 四、

## 五、

## 六、

## 七、

## 八、