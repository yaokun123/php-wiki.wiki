# JAVA多线程之间的通信

## 一、线程间通信-示例
> 多个线程在处理同一个资源，但是任务不同。

```
//资源
class Resource{
    String name;
    String sex;
}

//输入
class Input implement Runnable{
    Resource r;
    Input(Resource r){
        this.r = r;
    }
    public void run(){
        int x = 0;
        while(true){
            if(x%2==0){
                r.name = "mike";
                r.sex = "man";
            }else{
                r.name = "丽丽";
                r.sex = "女";
            } 
            x++;    
        }
    }
}

//输出
class Output implement Runnable{
    Resource r;
    Output(Resource r){
        this.r = r;
    }
    public void run(){
        while(true){
            System.out.println(r.name+"..."+r.sex);
        }
    }
}

class Demo{
    public static void main(String[] args){
        Resource r = new Resource();
        Input i = new Input(r);
        Output o = new Output(r);

        Thread t1 = new Thread(i);
        Thread t2 = new Thread(o);

        t1.start();
        t2.start();
    }
}
```
由于读和写不同步，所以会造成数据混乱

修改如下：

```
//输入
class Input implement Runnable{
    Resource r;
    Input(Resource r){
        this.r = r;
    }
    public void run(){
        int x = 0;
        while(true){
            synchronized(this.r){
                if(x%2==0){
                    r.name = "mike";
                    r.sex = "man";
                }else{
                    r.name = "丽丽";
                    r.sex = "女";
                } 
                x++;
            }    
        }
    }
}

//输出
class Output implement Runnable{
    Resource r;
    Output(Resource r){
        this.r = r;
    }
    public void run(){
        while(true){
            synchronized(this.r){
                System.out.println(r.name+"..."+r.sex);
            }
        }
    }
}
```