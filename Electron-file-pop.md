# Electron 选择文件对话框

对话框一般会有选择文件对话框，保存文件对话框和确认对话框。

## 一、对话框相关API讲解
我们先来看一下打开对话框的相关API，打开文件选择对话框可以使用dialog.showOpenDialog()方法来打开，它有两个参数，一个是设置基本属性，另一个是回调函数，如果是异步可以使用then来实现。

* title ： String (可选)，对话框的标题

* defaultPath ： String (可选),默认打开的路径

* buttonLabel ： String (可选), 确认按钮的自定义标签，当为空时，将使用默认标签

* filters ： 文件选择过滤器，定义后可以对文件扩展名进行筛选

* properties：打开文件的属性，比如打开文件还是打开文件夹，甚至是隐藏文件。

对基本的API了解以后，就可以写代码看看具体的效果了。

## 二、选择对话框练习


在根目录新建一个demo4.html文件，然后编写一个按钮，点击按钮可以打开窗口选择文件。

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <button id="openBtn">打开文件</button>
</body>

<script>
    const {dialog} = require('electron').remote
    var openBtn = document.getElementById('openBtn');
    openBtn.onclick = function(){
        dialog.showOpenDialog({
            title:'请选择你喜欢的小姐姐照片'
        })
    }

</script>

</html>
```

写完后记得把main.js中的引入页面改成demo4.html代码如下：

```
mainWindow.loadFile("demo4.html");
```

使用electron . 预览一下，可以看到，已经可以顺利打开文件选择窗口了。

## 三、