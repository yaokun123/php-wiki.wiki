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
元素的scrollWidth只读属性以px为单位返回元素的内容区域宽度或元素的本身的宽度中更大的那个值。
若元素的宽度大于其内容的区域（例如，元素存在滚动条时）, scrollWidth的值要大于clientWidth。

元素内容 + padding + (盒子一侧外边距)
```
对比scrollHeight即可


## 二、client

### 1.clientTop
```
一个元素顶部边框的宽度（以像素表示）。不包括顶部外边距或内边距。clientTop 是只读的。
```
![](https://github.com/yaokun123/images/blob/master/github/html/client_top.png)

### 2.clientHeight
```
这个属性是只读属性，对于没有定义CSS或者内联布局盒子的元素为0，否则，它是元素内部的高度(单位像素)
包含内边距，但不包括水平滚动条、边框和外边距。
```
![](https://github.com/yaokun123/images/blob/master/github/html/client_height.png)

### 3.clientLeft
```
表示一个元素的左边框的宽度，以像素表示。
如果元素的文本方向是从右向左（RTL, right-to-left），并且由于内容溢出导致左边出现了一个垂直滚动条，则该属性包括滚动条的宽度。clientLeft 不包括左外边距和左内边距。clientLeft 是只读的。
```
对比clientTop

### 4.clientWidth
```
Element.clientWidth 属性表示元素的内部宽度，以像素计。该属性包括内边距，但不包括垂直滚动条（如果有）、边框和外边距。

元素内容 + padding
```
对比clientHeight

## 三、offset

### 1.offsetTop
```
HTMLElement.offsetTop 为只读属性，它返回当前元素相对于其 offsetParent 元素的顶部的距离。
```
![](https://github.com/yaokun123/images/blob/master/github/html/offset_top.png)

### 2.offsetHeight
```
HTMLElement.offsetHeight 是一个只读属性，它返回该元素的像素高度，高度包含该元素的垂直内边距和边框，且是一个整数。
```
![](https://github.com/yaokun123/images/blob/master/github/html/offset_height.png)

### 3.offsetLeft
```
HTMLElement.offsetLeft 是一个只读属性，返回当前元素左上角相对于  HTMLElement.offsetParent 节点的左边界偏移的像素值。
```
对比offsetTop


### 4.offsetWidth
```
HTMLElement.offsetWidth 是一个只读属性，返回一个元素的布局宽度。

元素内容 + padding + border
```
对比offsetHeight

### 5.offsetParent
```
HTMLElement.offsetParent 是一个只读属性，返回一个指向最近的（closest，指包含层级上的最近）包含该元素的定位元素。
如果没有定位的元素，则 offsetParent 为最近的 table, table cell 或根元素（标准模式下为 html；quirks 模式下为 body）。
当元素的 style.display 设置为 "none" 时，offsetParent 返回 null。
offsetParent 很有用，因为 offsetTop 和 offsetLeft 都是相对于其内边距边界的。
```

![](https://github.com/yaokun123/images/blob/master/github/html/all.png)