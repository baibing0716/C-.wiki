# 一、多线程编程
> 终端打印显示不同的颜色骚操作
```
#define COLOR(a, b) "\033[" #b "m" a "\033[0m"
#define GREEN(a) COLOR(a, 32)
#define RED(a) COLOR(a, 31)

printf(GREEN("Hello"));       // 显示绿色
printf(RED("shang hai"));     // 显示红色
```
## 1.1 多线程编程前言 
```
（1） 并发、并行的概念

并行： 指两个或两个以上的独立操作同时进行

并发： 指一个时间段内同时执行多个操作（多进程并发、多线程并发）

（2） 多线程是编程的目的------C++高性能-----任务并行（任务划分）、数据并行（数据组合）

C++开发程序实现实时性、吞吐量、并发手段：  （1） 并发（多进程、多线程）   （2）异步      （3）缓存

（3） 多进程、多线程并发的编程方式比较

多进程并发优点：
              （1） 进程间通信的机制相对于线程更加安全

              （2） 能够很容易的将一台机器上的多进程程序部署在不同的机器上（如果通信机制选取的是套接字的话）

多进程并发缺点：
              （1）进程间通信较为复杂，速度相对线程间的通信更慢。 pipe、signal、msgque、shmget、存储映射I/O(mmap)、sem（信号量）、socket等

              （2）进程所占的系统资源比线程大

多线程并发优点：
              （1）多线程共享进程的一些数据（静态数据、全局变量），多线程通信开销比进程小

              （2）线程启动比进程快，占用系统资源更少

多线程并发缺点：
              （1）共享数据过于灵活，为了维护正确的共享数据，code会比较复杂

              （2）无法部署到分布式系统上
```
## 1.2 thread的API
```
(1) t.get_id();                    // 获取pthreadID

(2) bool flag = t.joinable();      // 判断线程是否joinable状态

(3) t.join();                      // 让主线程阻塞直至t线程运行完成

(4) t.detach();                    // 当前t线程所有权和控制权转移给守护进程，当前主线程无法与该线程进行通信

(5) swap

(6) sleep_for()

(7) sleep_until()

(8) yield();
```
## 1.3 线程创建
```
原理： C++线程类构造函数本质是 可变参数模板，可以传递任意多个参数，第一个参数【可调用对象】，其余的参数【可调用对象的参数】

// (1) 普通函数 

void fun1() {}

void fun2(int i) {}

void fun3(int i, string str) {}

thread t1(fun1);

thread t2(fun2, 99);

thread t3(fun3, 99, "shanghai");

t1.join();
t2.join();
t3.join();

// (2) thread构造函数不支持 可重载的函数作为函数的入口
void fun1() {}

void fun1(int i) {}

thread t1(fun1);                           // XXXXXX 报错：不匹配的函数调用（重载函数不识别）
t.join();

// (3) 匿名函数
thread t1([]() {
    cout << "hello world" << endl;
});
thread t2([](string name) {
    cout << "hello" << name << endl;
});

// (4) 结合std::function
class A {
public:
   void fun(int i, int j) {}
}

A a;
std::function<void(int, int)> f = std::bind(&A::fun, &a, std::placeholders::_1, std::placeholders::_2);
std::thread(f, 1, 2);

// (5) 线程给可调用对象传递参数是以传值的方式传递，传引用std::ref(val);
class Factor {
    void operator()(std::string& msg) {
        msg = "shanghai";
    }
};
int main() {
    Factor f;

    string m = "hello";
    thread t(f, std::ref(m));
    t.join();

    cout << m << endl;
    return 0;
}
```