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

## 二、线程间通信-等待唤醒机制
> 涉及的方法
1、wait()：是让线程处于冻结状态，释放cpu的执行权和执行资格。被wait的线程会被存储到线程池中。
2、notify()：唤醒线程池中一个线程（任意）。
3、notifyAll()：唤醒线程池中的所有线程。

> 注意：这些方法都必须定义在同步中。因为这些方法是用于操作线程状态的方法。必须要明确到底操作的是哪一个锁上的线程。

> 为什么操作线程的方法定义在Object类中？
因为这些方法是监视器的方法，监视器其实就是锁，而锁就是任意的对象，所以任意的对象可以调用的方法必须定义在Object中。

```
//资源
class Resource{
    String name;
    String sex;
    boolean flag = false;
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
            synchronized(this.r){
                if(this.r.flag){
                    try{
                        this.r.wait();
                    }catch(InterruptedException){}
                }

                if(x%2==0){
                    this.r.name = "mike";
                    this.r.sex = "man";
                }else{
                    this.r.name = "丽丽";
                    this.r.sex = "女";
                }
                this.r.flag = true;
                this.r.notify();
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
                if(!this.r.flag){
                    try{
                        this.r.wait();
                    }catch(InterruptedException){}
                }
                System.out.println(this.r.name+"..."+this.r.sex);
                this.r.flag = false;
                this.r.notify();
            }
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