# jQuery

## 一、为什么要学习jQuery
* 1、使用javascript开发过程中，有许多的缺点：
```
1、查找元素的方法太少，麻烦。
2、遍历伪数组很麻烦，通常要嵌套一大堆的for循环。
3、有兼容性问题。
4、要想实现简单的动画效果，也很麻烦。
5、代码冗余。
6、js注册事件会被覆盖。
```
* 2、jQuery的优点：
```
1、出色的浏览器兼容性。
2、强大的选择器。
3、出色的DOM操作的封装。
4、完善的Ajax支持。
5、链式操作方式。
6、隐式迭代。
7、丰富的插件支持。
```
* 3、jQuery初体验
```
1、需要引入jQuery文件：<script src="jquery-1.12.4.js"></script>
2、入口函数的标准：
//window.onload=function(){}只能使用一次
$(document).ready(function(){//dom结构加载完成之后立即执行，可重复使用多次。
    $("div").show(3000);//加上时间会有动画效果
    //隐式迭代：偷偷的遍历，jquery会自动的遍历，不需要我们遍历。
})
```
* 4、jQuery对象与DOM对象
```
1、jQuery对象是通过jQuery方法包装后的对象，可以使用jQuery中的属性和方法。
2、DOM对象式DOM节点对象，可以使用DOM下的属性和方法。
3、jQuery对象和DOM对象的属性和方法不可以混合使用。
4、jQuery对象和DOM对象可以相互转换。

jQuery对象转为DOM对象：
jQuery对象是一个类似数组，可以通过[index]的方法得到相应的DOM对象。
另一种方法事故jQuery本身提供的，通过get(index)方法得到相应的DOM对象。

DOM对象转为jQuery对象：
对于一个DOM对象，只需要用$()把DOM对象包装起来就可以获得一个jQuery对象了。
```
