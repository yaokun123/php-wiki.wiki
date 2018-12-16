# IO流

## 一、输入流&输出流
```
输入流和输出流相对于内存设备而言。
将外设中的数据读取到内存中：输入
将内存中的数据写入到外设中：输出
```

## 二、字节流&字符流
```
字符流的由来：
其实就是：字节流读取文字字节数据后，不直接操作而是先查找指定的编码表，获取对应的文字。
再对这个文字进行操作。简单说：字节流+编码表
```

## 三、IO常用的基类
```
字节流的抽象基类：InputStream/OutputStream
字符流的抽象基类：Reader/Write

注：由这四个类派生出来的子类名称都是以其父类名作为子类名的后缀。
如：InputStream的子类FileInputStream
如：Reader的子类FileReader
```

## 四、FileWrite
```
public static void main(String[] args) throws IOException{
    //创建一个可以往文件中写入字符数据的字符输出流对象
    //既然是往一个文件中写入文字数据，那么再创建对象时，就必须明确该文件（用于存储数据的目的地）

    //如果文件不存在，则会自动创建。如果文件存在，则会被覆盖
    FileWrite fw = new FileWrite("demo.txt");

    //调用write对象中的write(string)方法，写入数据。
    //其实数据写到临时存储缓冲区中
    fw.write("abcde");

    //进行刷新，将数据直接写到目的地中
    fw.flusg();

    //关闭流，关闭资源，在关闭前会先调用flush刷新缓冲区中的数据到目的地。
    fw.close();
    
}
```

* 换行和续写
```
//换行
fw.write("abcd\r\nhahah");
private static final String LINE_SEPARATOR = System.getProperty("line.separator");

//续写
//如果构造函数中加入true，可以实现对文件进行续写。
FileWrite fw = new FileWrite("demo.txt"，true);
```

* 异常处理
```
public static void main(String[] args){
    FileWrite fw = null;
    
    try{
        fw = new FileWrite("demo.txt",true);
        fw.write("abcde"+LINE_SEPARATOR+"hahaha");
    }catch(IOException e){
        System.out.println(e.toString());
    }finally{
        try{
            fw.close();
        }catch(IOException e){
            throw new RuntimeException("关闭失败");
        }
    }
}
```

## 五、FileReader
```
public static void main(String[] args) throws IOException{
    //创建读取字符数据的流对象
    //在创建读取流对象是，必须要明确被读取的文件。一定要确定该文件是存在的。
    FileReader fr = new FileReader("demo.txt");

    //用reader中的read方法读取字符
    int ch = fr.read();
    System.out.println(ch);
    while(ch=fr.read()!=-1){
        System.out.println(ch);
    }

    fr.close();
}

//使用read(char[])读取文本文件数据
//先创建字符数组
char[] buf = new char[3];
//将读取到的字符存储到数组中
int num = fr.read(buf);
System.out.println(new String(buf));

int len = 0;
while(len=fr.read(buf)!=-1){
    System.out.println(new String(buf,0,len));
}

```