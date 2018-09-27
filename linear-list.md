# 线性表

## 一、线性表的定义
线性表(List)：由零个或多个数据元素组成的有限序列。

这里需要强调几个关键的地方：
>首先它是一个序列，也就是说元素之间是有个先来后到的。

>若元素存在多个，则第一个元素无前驱，而最后一个元素无后继，而其他元素都有且只有一个前驱和后继。

>另外，线性表强调是有限的，事实上无论计算机发展多强大，它所处理的元素都是有限的。

## 二、数据类型的定义
数据类型：是指一组性质相同的值的集合及定义在此集合上的一些操作的总称（整型、浮点型、字符型）。

## 三、线性表的抽象数据类型

### Operation
>InitList(*L)：初始化操作，建立一个空的线性表。

>ListEmpty(L)：判断线性表是否为空表，若线性表为空，返回true,否则返回false。

>ClearList(*L)：将线性表清空。

>GetElem(L,i,*e)：将线性表L中的第i个位置元素值返回给e。

>LocateElem(L,e)：在线性表L中查找与给定值e相等的元素，如果查找成功，返回该元素在表中序号表示成功。否则，返回0表示失败。

>ListInsert(*L,i,e)：在线性表L中第i个位置插入新元素e。

>ListDeleted(*l,i,*e)：删除线性表L中第i个位置元素，并用e返回其值。

>ListLength(L)：返回线性表L的元素个数。

```
//AUB

//La表示A集合，Lb表示B集合
void unionL(List *La,List Lb){
    int La_len ,Lb_len,i;
    ElemType e;
    
    La_len = ListLength(*La);
    Lb_len = ListLength(Lb);
    
    for(i = 1;i<=Lb_len;i++){
        GetElem(Lb,i,&e)
        if(!LocateElem(*La,e)){
            ListInsert(La,++La_len,e);
        }
    }
}
```

## 四、线性表的顺序存储结构
线性表的顺序存储结构，指的是用一段地址连续的存储单元依次存储线性表的数据元素。（像C语言的数组）

>物理上的存储方式实际上就是在内存中找个初始地址，然后通过占位的形式，把一定的内存空间给占了，然后把相同数据类型的数据元素依次存放在这块空地中。

```
顺序存储结构的结构代码

#define MAXSIZE 20
typedef int ElemType;
typedef struct{
    ElemType data[MAXSIZE];
    int length;//线性表当前长度
} SqList;
```
大家看到了，这里我们封装了一个结构，事实上就是对数组进行封装，增加了一个当前长度的变量罢了。

总结下，顺序存储结构封装需要三个属性：
> 1.存储空间的起始位置，数组data，它的存储位置就是线性表存储空间的存储位置。

> 2.线性表的最大存储容量：数组的长度MAXSIZE

> 3.线性表的当前长度：length

### 地址计算方法
假设ElemType占用的是C个存储单元（字节），那么线性表中第i+1个数据元素和第i个数据元素的存储位置关系是(Loc表示获得存储位置的函数)：LOC(ai+1) = LOC(ai) + c;

所以对于第i个数据元素ai的存储位置可以由a1推算出：LOC(ai) = LOC(a1) + (i-1)*c;

通过这个公式，我们可以随时计算出线性白哦中任意位置的地址，不管它是第一个还是最后一个，都是相同的时间。那么它的存储时间性能当然就为O(1)，我们通常称为随机存储结构。

### 获得元素操作
实现GetElem的具体操作，即将线性表L中的第i个位置元素值返回。就程序而言非常简单了，我们只需要把数组第i-1下标的值返回即可。

GetElem.c
```
#define OK 1
#define ERROR 0
#define TRUE 1
#define FALSE 0

typedef int Status;
//Status是函数的类型，其值是函数结果的状态码，入OK等。
//初始条件：顺序线性表L已存在，1 <= i <= ListLength(L)
//操作结果：用e返回L中第i个数据元素的值

Status GetElem(SqList L,int i,ElemType *e){
    if(L.length == 0 || i < 1 || i>L.length){
        return ERROR;
    }
    *e = L.data[i-1];
    return OK;
}
```

### 插入操作
插入算法的思路：

> 1.如果插入位置不合理，抛出异常；

> 2.如果线性表长度大于等于数组长度，则抛出异常或动态增加数组容量；

> 3.从最后一个元素开始向前遍历到第i个位置，分别将他们都向后移动一个位置；

> 4.将要插入元素填入位置i处；

> 5.线性表长度+1。

ListInsert.c
```
//初始条件：顺序线性表L已存在，1<=i<=ListLength(L)
//操作结果：在L中第i个位置之前插入新的数据元素e,L长度+1

Ststus ListInsert(SqList *L,int i;ElemTYpe e){
    int k;
    if(L->length == MAXSIZE){//顺序线性表已经满了
        return ERROR;
    }
    if(i<1 || i>L->length){//当i不在范围内时
        return ERROR;
    }
    if(i<= L->length){//若插入元素位置不再表尾
        //要将插入位置后元素向后移动一位
        for(k=L->length-1;k>=i-1;k--){
            L->data[k+1] = L->data[k];
        }
    }
    L->data[i-1] = e;//将新元素插入
    L->length++;
    return OK;
}
```

### 删除操作
删除算法的思路

> 1.如果删除位置不合理，抛出异常；

> 2.取出要被删除的元素；

> 3.从删除元素位置开始遍历到最后一个元素位置，分别将他们都向前移动一个位置；

> 4.表长-1。

ListDeleted.c
```
//初始条件：顺序线性表L已存在，1<=i<=ListLength(L)
//操作结果：删除L的第i个数据元素，并用e返回其值，L的长度-1

Status ListDeleted(SqList *L,int i,ElemType *e){
    int k;
    
    if(L->length == 0){
        return ERROR;
    }
    if(i<1 || i>L->length){
        return ERROR;
    }
    *e = L->data[i-1];

    if(i<L->length){
        for(k=i;k<L->length;k++){
            L->data[k-1] = L->data[k];
        }
    }

    L->length--;
    return OK;
}
```

### 性能分析
现在我们分析一下，插入和删除的时间复杂度。

最好的情况：插入和删除操作刚好要求在最后一个位置，因为不需要移动任何元素，所以此时的时间复杂度为O(1)。

最坏的情况：如果要插入和删除的位置是第一个元素，那就意味着要移动所有的元素像狗或者向前，所以这个时间复杂度为O(n)。

至于平均情况，就去中间值O((n-1)/2) = O(n)。

### 线性表的优缺点
线性表的顺序存储结构，在存、读数据时，不管是哪个位置，时间复杂度都是O(1)。而在插入或删除时，使劲复杂度都是O(n)。

这就说明，他比较适合元素个数比较稳定，不经常插入和删除，而更多的操作是存取数据的应用。

```
优点：
1、无需为表示表中元素之间的逻辑关系而增加额外的存储空间。
2、可以快速的存取表中的任意位置的元素。

缺点：
1、插入和删除操作需要移动大量元素。
2、当线性表长度变化较大时，难以确定存储空间的容量。
3、容易造成存储空间的“碎片”。
```

## 五、线性表的链式存储结构
