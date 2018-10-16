#HTML5

## 一、认识HTML5
HTML5并不仅仅只是作为HTML标记语言的一个**最新版本**，更重要的是它制定了Web应用开发的一系列标准，成为第一个将Web做为应用开发平台的HTML语言。

HTML5定义了一系列**新元素**，如新语义标签、智能表单、多媒体标签等，可以帮助开发者创建丰富互联网应用，还提供了一系列的**Javascript API**，如地理位置、重力感应、硬件访问等，可以在浏览器内实现类原生应用，甚至结合Canvas我们可以开发网页版游戏，同时结合**CSS3**的过渡、转换、动画等特性，可以极大的增强用户的体验，提升开发功能的可应用性。

我们日常讨论的H5其实是一个**泛称**，它指的是由HTML5+CSS3+Javascript等奇数组合而成的一个**应用开发平台**。

## 二、语法规范
随着Web技术的更新，HTML爷先后经历了HTML4.01、XHTML1.0、HTML5几个重要的版本，在版本的演变过程中新增或废除了一些属性，同时对语法规范也做了一些调整，为了能够保证浏览器可以兼容不同版本语法规范，我们可以使用<!DOCTYPE>指示浏览器应该如何处理我们的HTML。

> html:4s+tab    html:4t+tab
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html lang="en">
<head>
    <meta http-equiv="Content-Type" content="text/html;charset=UTF-8">
    <title>Document</title>
</head>
<body>

</body>
</html>
```

>html:xt+tab     html:xs+tab
```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
        "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
    <meta http-equiv="Content-Type" content="text/html;charset=UTF-8">
    <title>Document</title>
</head>
<body>

</body>
</html>
```

> !+tab    html:5
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>

</body>
</html>
```

HTML5在语法规范上也做了比较大的调整，去除了许多冗余，书写规则更加简洁、清晰。

通过以上的比较我们可以总结得出HTML5在语法规范上的特点：

> 1、更简洁

> 2、更宽松

但是我们在实际开发中应规范书写，不建议太随意！并且现在基本上所有网站都采用HTML5的语法规范。

## 三、语义化