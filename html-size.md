# HTML中的offset、client、scroll问题

## 一、scroll
### 1.scrollTop
```
Element.scrollTop属性可以获取或设置一个元素的内容垂直滚动的像素数。

一个元素的scrollTop值是：这个元素的顶部（到）它的可见内容的顶部之间的距离。
当一个元素没有产生垂直方向的滚动条，那么它的scrollTop值为0。
```
![](https://github.com/yaokun123/images/blob/master/github/html/scroll_top.png)

### 2.scrollHeight
```
Element.scrolllHeight这个只读属性是一个元素内容的度量，包括由于益处导致的视图中不可见内容。

scrollHeight的值等于该元素在不使用滚动条的情况下为了适应视口中所有内容所需要的最小高度。

没有垂直滚动条的情况下，scrollHeight值与元素视图填充所有内容所需要的最小值clientHeight相同。包括元素的padding，但不包括元素的
border和margin。
```
注意：该属性将会对值四舍五入取整。如果需要小数值，使用：Element.getBoundingClientRect()

![](https://github.com/yaokun123/images/blob/master/github/html/scroll_height.png)


***

_问题与解决方案：判定元素是否滚动到底_

如果元素滚动到底，下面等式返回true，没有则返回false

```
element.scrollHeight - element.scrolllTop === element.clientHeighht
```

### 3. scrollLeft
```
Element.scrollLeft属性可以获取或设置一个元素的滚动条到元素左边的距离。

一个元素的scrollLeft值是：这个元素的顶部（到）它的可见内容的顶部之间的距离。
当一个元素没有产生水平方向的滚动条，那么它的scrollLeft值为0。

设置或获取位于对象左边界和窗口中目前可见内容的最左端之间的距离
```
对比scrollTop即可

### 4.scrollWidth
```
元素的scrollWidth只读属性以px为单位返回元素的内容区域宽度或元素的本身的宽度中更大的那个值。若元素的宽度大于其内容的区域（例如，元素
存在滚动条时）, scrollWidth的值要大于clientWidth。
```
对比scrollHeight即可


## 二、client

### 1.clientTop
```
一个元素顶部边框的宽度（以像素表示）。不包括顶部外边距或内边距。clientTop 是只读的。
```
![](https://github.com/yaokun123/images/blob/master/github/html/client_top.png)