# 排序算法

## 零、常见排序列表

中文名称 | 英文名称 |  平均时间复杂度 | 最坏时间复杂度 | 最好时间复杂度 | 空间复杂度 | 稳定性  
-|-|-|-|-|-|-
选择排序 | Selection | n^2 | n^2 | n^2 | 1 | 不稳 |
冒泡排序 | Bubble| n^2 | n^2 | n | 1 | 稳 |
插入排序 | Insertion| n^2 | n^2 | n | 1 | 稳 |
堆排序 | heap | nlog~2n | nlog~2n | nlog~2n | 1 | 不稳 |
希尔排序 | Shell | n^1.3 | n^2 | n | 1 | 不稳 |
归并排序 | Merger | nlog~2n | nlog~2n | nlog~2n | n | 稳 |
快速排序 | Quick | nlog~2n | n | nlog~2n | log~2n | 不稳 |
桶排序 | Bucket | n+k | n^2 | n | n+k | 稳 |
计数排序 | Counting | n+k | n+k | n+k | n+k | 稳 |
基数排序 | Radix | n*k | n*k | n*k | n+k | 稳 |


```
西风烈，
长空雁叫霜晨月。
霜晨月，
马蹄声碎，
喇叭声咽。
雄关漫道真如铁，
而今迈步从头越。
从头越，
苍山如海，
残阳如血。
---------------------------------
选泡插
快归堆希桶计基，
恩方恩老恩一三，
对恩加k恩乘k，
不稳稳稳不稳稳，
不稳不稳稳稳稳！
```

## 一、选择排序
最简单，最没用

```
一遍一遍过滤数组，每次选择出最小（最大）的数

$list = [3,8,5,1,9,4,7];

for ($i=0;$i<count($list)-1;$i++){
    $index = $i;
    
    for($j=$i+1;$j<count($list);$j++){
        if($list[$index]>$list[$j]){
            $index = $j;
        }
    }
    $tmp = $list[$i];
    $list[$i] = $list[$index];
    $list[$index] = $tmp;
}

print_r($list);
```
