# 一、多线程并发
## 1.1 C++多线程的概述
```
多线程并发概念： 同一个进程中多个线程共享相同的地址空间，可以访问进程中大部分数据，线程之间可以通过【指针】和【引用】进行数据传递；

                线程是依附进程而存在，但线程可以有独立运行的指令序列

头文集： #include <thread>

线程的状态：创建、启动、终止、等待、分离等

线程的属性：线程ID、休眠、让出时间片
```
## 1.2 C++线程的API
```
（1）std::thread 【允许移动，不允许拷贝】

thread() no except;                                                // 无参构造-----空线程对象

template<class Function, class... Arg>                             // 带参构造-----函数指针、仿函数、lambda对象、function对象等， args是一个可变参数列表
explicit thread(Function&& f, Args&&... args);

thread(thread&& Other) noexcept;                                   // 移动构造-----把thread Other对象的所有权进行转移

thread(const thread&) = delete;                                    // 不允许拷贝构造
```