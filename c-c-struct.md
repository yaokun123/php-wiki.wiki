# 结构体

结构体是复合类型，把多个相同或不同类型的数据存放在一块连续的内存中

## 一、结构体定义和初始化
定义结构体时，它只是一个类型（模版），没有空间，不可以给结构体成员赋值
```
//关键字 struct 代表这是一个结构体类型
//stu是这个结构体的名字
//整个结构体的类型是struct stu
struct stu{
    int id;
    int age;
    char name[128];
};
```

定义结构体同时定义变量
```
struct stu{
    int id;
    int age;
    char name[128];
} a,b;//定义类型时，同时定义了两个结构体变量struct stu a,b;
```

## 二、结构体变量的赋值
> 通过结构体变量操作成员，使用点域.操作

> 通过结构体地址操作成员，使用->

```
#include<stdio.h>
#include<string.h>

struct stu{
    int id;
    int age;
    char name[128];
};

int main(){

    struct stu a = {//全部成员初始化
        1,
        20,
        "test"
    };

    struct stu b = {//给部分成员初始化，其他成员内容为0
        .age = 18
    };

    //通过结构体变量操作成员，使用点域.操作
    struct stu c;
    c.age = 28;
    c.id = 520;
    //c.name = "haha";//数组名是一个常量，不能这么赋值
    strcpy(c.name,"haha");
    printf("%d %d %s\n",c.id,c.age,c.name);


    //通过结构体地址操作成员，使用->
    struct stu d;
    (&d)->id = 100;
    (&d)->age = 18;
    strcpy((&d)->name,"hello world");
    printf("%d %d %s\n",(&d)->id,(&d)->age,(&d)->name);
    return 0;
}
```

## 三、结构体数组

