# Pycharm的基本使用

## 一、在pycharm下为你的python项目配置python解析器
```
Project:当前项目名 > Project Interpreter > add Local
```

## 二、在pycharm下创建python文件、python模块
```
File > New > Python File
File > New > Python Package
```

## 三、使用Pycharm安装Python第三方模块
```
Project:当前项目名 > Project Interpreter > 点击右侧绿色小加号
```

## 四、Pycharm基本设置，例如不使用tab、tab=4空格、字体、字体颜色、主题、脚本头设置、显示行号等。如何导出和导入自定义设置
```
1、不使用tab、tab=4空格：Edit > Code Style > Python
2、字体、字体颜色：Edit > Colors & Fonts > Python
3、关闭自动更新：Appearance & Behavior > System Settings > Updates
4、脚本头设置：Edit > File and Code Templates > Python Script
5、显示行号：Edit > General > Appearance > Show line numbers
6、右侧竖线是PEP8的代码规范，提示一行不要超过120个字符
7、导出、导入你自定义的配置：File > Export Settings/Import Settingd
```

## 五、常用快捷键，例如复制当前行、删除当前行、批量注释、缩进、查找和替换
```
1、Ctrl + D：复制当前行
2、Ctrl + E：删除当前行
3、Shift + Enter：快速换行
4、Ctrl + /：快速注释（选中多行后可以批量注释）
5、Tab：缩进当前行（选中多行后可以批量缩进）
6、Shift + Tab：取消缩进（选中多行后可以批量取消缩进）
7、Ctrl + F：查找
8、Ctrl + R：替换
```

## 六、Pycharm安装插件，例如Markdown support、数据库支持插件等
```
1、Plugins > Browse repositories（下方三个按钮中间那个）> 搜索‘markdown support’ > install
2、右上角View有三个选项可选，一般我们都用中间那个左侧编写，右侧实时预览
```

## 七、Git配置
```
1、需要本地安装好Git
2、Version Control > Git
3、配置了Git等版本控制系统之后，可以很方便的diff查看文件的不同
```

## 八、常用操作指南。
例如复制文件路径、在文件管理器中打开、快速定位、查看模块结构视图、tab批量换space、TODO使用、debug使用
```
1、复制文件路径：左侧文件列表右键选中文件 > Copy Path
2、在文件管理器中打开：右键选中的文件 > 往下找到Show In Explorer
3、快速定位：Ctrl + 某些内建模块之后，点击在源文件中展开
4、查看结构：IDE左侧边栏Structure查看当前项目的结构
5、tab批量换space：Edit > Convert Indents
6、TODO使用：# TODO要记录的事情
7、Tab页上右键 > Move Right(Down)，把当前Tab页移到窗口右边（下边），方便对比
8、文件中右键 > Local History能够查看文件修改前后的对比
```

## 九、如何去掉烦人的波浪线，PEP8又是什么
```
1、单独一行注释：#+1空格+注释内容
2、代码后跟着的注释：2个空格 + # + 1个空格 + 注释内容
```