# 

## 一、将列的数字序号转成字母使用,代码如下:
```
// 从0,1,2,3,..开始,相应返回返回 A,B,C,...Z,AA,AB,...
PHPExcel_Cell::stringFromColumnIndex($i); 
```

## 二、将列的字母转成数字序号使用,代码如下:
```
PHPExcel_Cell::columnIndexFromString('AA');
```