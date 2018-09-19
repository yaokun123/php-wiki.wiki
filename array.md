# 数组和常用算法

## 一、理解C语言中的数组
### 数组是一个变量，由数组类型相同的一组元素组成

### 数组的结构和基本要素
>标识符：数组的名称，用于区分不同的数组

>数组元素：向数组中存放的数据

>元素下标：对数组元素进行编号

>元素类型：数组元素的数据类型

### 数组只有一个名称，及即标识符（用来表示数组的变量名）
### 元素下标标明了元素在数组中的位置，从0开始
### 数组重的每个元素都可以通过下标来访问
### 数组长度固定不变，避免数组越界

## 二、一维数组
### 语法
>datatype arrayName[size];

### 初始化一维数组
```
//正确，后面的元素个数与声明的一致
int years[6] = {2012,2013,2014,2015,2016,2017};

//正确，后面的5个元素未初始化，默认值为0
int months[12] = {1,3,5,7,8,10,12};

//正确：元素个数为2
int days[] = {1,15};

//错误：未知元素个数
int array[] = {};
```

## 三、数组排序
### 1.冒泡排序
将相邻的两个数两两比较，每次外循环都将最大（最小）的数移到最后，如果后一个数小于（大于）前一个数，两个数交换。
```
#include <stdio.h>
int main(){
    int arr[8] = {9,5,6,12,1,3,18,11};
    int array_length = sizeof(arr)/sizeof(arr[0]);
    int i = 0,j = 0,tmp;
    for(int i = 0;i<(array_length-1);i++){
        for(int j = 0;j<(array_length-1-i);j++){
            if(arr[j]<arr[j+1]){
                tmp = arr[j];
                arr[j] = arr[j+1];
                arr[j+1] = tmp;
            }
        }
    }

    //打印排序过后的数组
    for(int k = 0;k<array_length;k++){
        printf("%d,",arr[k]);
    }
}
```

性能测试
```
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

unsigned long long a[50000000];
double maopao(unsigned long long a[],int n){
    int i,j,temp;
    clock_t beg,end;//起始时间和结束时间
    double time;
    beg = clock();
    for(i=0;i<n-1;i++){
        for(j=0;j<n-1-i;j++){
            if(a[j]<a[j-1]){
                temp = a[j];
                a[j] = a[j+1];
                a[j+1] = temp;
            }
        }
    }
    end = clock();
    time = (double)(end-beg);//CLOCKS_PER_SEC
    return time;//运行时间
}




int main(){
    int n,i;
    printf("请输入一个数：");
    scanf("%d",&n);
    srand(time(NULL));
    for(i=0;i<n;i++){//随机生成带牌数组
        a[i] = rand();
    }
    printf("冒泡排序运行时间%f\n",maopao(a,n));


    for(i=0;i<n;i++){
        a[i] = i;
    }
    printf("最好情况下，冒泡排序法表现如下：%f秒\n",maopao(a,n));


    for(i=0;i<n;i++){
        a[n-i-1] = i;
    }
    printf("最坏情况下，冒泡排序法表现如下：%f秒\n",maopao(a,n));
    return 0;
}
```
请输入一个数：100000\
冒泡排序运行时间31747605.000000\
最好情况下，冒泡排序法表现如下：23207438.000000秒\
最坏情况下，冒泡排序法表现如下：34457264.000000秒\
