```
<?php
/**
 * Created by PhpStorm.
 * User: yaokun
 * Date: 2019/4/20
 * Time: 下午2:24
 */


/**
 * 排序（插入排序、冒泡排序、选择排序、快速排序）
 */
//插入排序
$arr = [1,6,2,4,3,18,10,9,5];
for($i=1;$i<count($arr);$i++){
    for($j=0;$j<$i;$j++){
        if($arr[$j]>$arr[$i]){
            $tmp = $arr[$j];
            $arr[$j] = $arr[$i];
            $arr[$i] = $tmp;
        }
    }
}
echo '插入排序';
print_r($arr);


//冒泡排序
$arr = [1,6,2,4,3,9,10,11,5];
for($i=0;$i<count($arr)-1;$i++){
    for($j=0;$j<count($arr)-$i-1;$j++){
        if($arr[$j]>$arr[$j+1]){
            $tmp = $arr[$j];
            $arr[$j] = $arr[$j+1];
            $arr[$j+1] = $tmp;
        }
    }
}
echo '冒泡排序';
print_r($arr);


//选择排序
$arr = [1,6,2,4,3,9,10,11,5];
for($i=0;$i<count($arr)-1;$i++){
    for($j=$i+1;$j<count($arr);$j++){
        if($arr[$i]>$arr[$j]){
            $tmp = $arr[$i];
            $arr[$i] = $arr[$j];
            $arr[$j] = $tmp;
        }
    }
}
echo '选择排序';
print_r($arr);


//快速排序
$arr = [1,6,2,4,3,9,10,11,5];
function quickSort($arr){
    if(count($arr)<=1){
        return $arr;
    }
    $base = $arr[0];
    $left_arr = [];
    $right_arr = [];
    for($i=1;$i<count($arr);$i++){
        if($arr[$i]<=$base){
            $left_arr[] = $arr[$i];
        }else{
            $right_arr[] = $arr[$i];
        }
    }

    $left_arr = quickSort($left_arr);
    $right_arr = quickSort($right_arr);

    return array_merge($left_arr,array($base),$right_arr);
}

$array = quickSort($arr);
echo '快速排序';
print_r($array);


/**
 * 栈、（逆波兰表示法:12+54+*、中缀表示法:(1+2)*(5+4)）
 * 队列、
 * 链表（单链表、双链表、循环链表、静态链表）
 */



/**
 * 搜索（线性搜索、二分搜索、散列法）
 */

//二分搜索
$arr = [1,3,4,6,8,10,11,17,20,38];

function search($arr,$value,$left=0,$right=0){
    $mid = floor(($left+$right)/2);
    if($left>$right){
        return -1;
    }
    if($arr[$mid] == $value){
        return $mid;
    }else if($arr[$mid] > $value){
        $right = $mid-1;
        return search($arr,$value,$left,$right);
    }else if($arr[$mid] < $value){
        $left = $mid + 1;
        return search($arr,$value,$left,$right);
    }
}

$index = search($arr,9,0,count($arr)-1);
echo $index;

```