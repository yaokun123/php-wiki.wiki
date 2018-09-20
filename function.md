# 函数

## 一、函数的定义
```
#include <stdio.h>

/*
#函数的定义

类型名 函数名(参数列表){函数体}
类型名是函数返回值的类型，如果函数没有返回值，类型名为void
*/


/*
# 函数的申明

所谓申明，就是告诉编译器我要使用这个函数，你现在没有找到它的定义不要紧，请不要
报错，稍后我会把定义补上

如果函数的定义写在函数的调用之后，必须写
如果函数的定义写在函数的调用之前，可以不写
*/

void print_c();//函数的申明

void print_c(){
    printf(" ###### \n");
    printf("##    ##\n");
    printf("##      \n");
    printf("##      \n");
    printf("##    ##\n");
    printf(" ###### \n");
}

int main(){
    print_c();//函数的调用
    printf("\n");
    print_c();
    printf("\n");
    print_c();
    return 0;
}
```

## 二、函数的参数和返回值
```
#include <stdio.h>

//函数的参数和返回值

/*
# 函数的参数
*/

int sum(int n);
int sum(int n){
    int sum = 0;;
    while(n>=0){
        sum+=n;
        n--;
    }
    return sum;
}

int cmp(int a,int b);
int cmp(int a,int b){
    if(a>=b){
        return a;
    }else{
        return b;
    }
}


int main(){
    int n;
    printf("请输入n的值:");
    scanf("%d",&n);
    int result;
    result = sum(n);
    printf("和为:%d\n",result);

    int max;
    max = cmp(5,4);
    printf("较大值为:%d\n",max);
    return 0;
}
```

## 三、参数和指针
```
#include <stdio.h>
//一个函数仅实现一个功能



//参数和指针


/**
# 传值和传址

指针也是一个变量，你可以通过参数传递给函数
*/

void swap(int x ,int y);
void swap(int x ,int y){
    int temp;
    printf("In swap互换前为x=%d,y=%d\n",x,y);
    temp = x;
    x = y;
    y = temp;
    printf("In swap互换后为:x=%d,y=%d\n",x,y);
}

void swap2(int *a, int *b);
void swap2(int *a, int *b){
    printf("In swap2互换前为a=%d,b=%d\n",*a,*b);
    int temp;
    temp = *a;
    *a = *b;
    *b = temp;
    printf("In swap2互换后为:a=%d,b=%d\n",*a,*b);
}
int main(){
    int x = 3,y = 5;
    printf("In main互换前为x=%d,y=%d\n",x,y);
    swap(x,y);
    printf("In main互换后为:x=%d,y=%d\n",x,y);


    printf("-------------------------------\n");
    int a = 3,b = 5;
    printf("In main互换前为a=%d,b=%d\n",a,b);
    swap2(&a,&b);
    printf("In main互换后为:a=%d,b=%d\n",a,b);

    return 0;
}
```

## 四、指针函数
```
#include <stdio.h>


//指针函数 与 函数指针

/**

#指针函数:使用指针变量作为函数的返回值

不要

*/

char *getWord(char c);
char *getWord(char c){
    switch(c){
            case 'A':
            return "Apple";
            case 'B':
            return "Banana";
            case 'C':
            return "Cat";
            case 'D':
            return "Dog";
            default:
            return "NULL";
    }
}
int main(){
    char input;
    printf("请输入一个字母:");
    scanf("%c",&input);

    printf("%s\n",getWord(input));

    return 0;
}
```

## 五、函数指针
```
#include <stdio.h>


//函数指针

//指向函数的指针
//int (*p)()

int square(int num);
int square(int num){
    return num*num;
}


int main(){
    int num;
    //申明一个函数指针
    int (*fp)(int);

    printf("请输入一个整数:");
    scanf("%d",&num);

    fp = square;

    printf("%d\n",(*fp)(num));
    return 0;
}
```

## 六、