# 指针

```
#include <stdio.h>

//指针

/**
# 指针：就是一个地址
# 指针变量：用来存放指针
# 指针变量与普通变量的区别：普通变量存放的是数据，指针变量存放的是地址
# 指针变量的类型：存放的地址指向的数据类型
*/


/**
# 定义指针变量：类型名 *指针变量名
#eg: char *pa;
#eg: int *pb;
*/


/**
# 取地址运算符和取值运算符

# 如果需要获取某个变量的地址，可以使用取地址运算符(&)
#eg:char *pa = &a;//char a = 'i';

# 如果需要访问指针变量指向的数据，可以使用取值运算符(*)
# eg:printf("%c,%d",*pa,*pb);
*/


int main(){
    //定义两个普通变量
    char a = 'F';
    int f = 123;

    //定义两个指针变量
    char *pa = &a;
    int *pb = &f;

    //打印指针变量指向的值
    printf("a = %c\n",*pa);
    printf("f = %d\n",*pb);

    //修改指针变量指向的值
    *pa = 'C';
    *pb += 1;

    //打印修改后的指针变量指向的值
    printf("now,a = %c\n",*pa);
    printf("now,f = %d\n",*pb);

    //打印指针变量占用的内存空间
    printf("sizeof pa = %d\n",sizeof(pa));
    printf("sizeof pb = %d\n",sizeof(pb));

    //打印指针变量指向的地址
    printf("the addr of a = %p\n",pa);
    printf("the addr of f = %p\n",pb);
    return 0;
}

/**
 # 避免访问未初始化的指针
 */

int main(){
    int *a;//此处的指针没有被初始化
    *a = 123;//间接访问很危险
    return 0;
}
```