一、 IO分类
```
IO分为两大类： 网络IO、文件IO

1）网络IO模型： 
              同步阻塞（BIO blocking）、

              同步非阻塞（NIO Non-Blocking）、

              IO多路复用（MIO Multiplexing）、

              异步IO（AIO Asynchronous)、

              信号驱动IO（SDIO signal-driven）

2）网络IO的设计模型

               Reactor模式

               Proactor模式

3）网络服务器的编程模型          1 + N + M            （1个监听线程、N个IO线程、M个worker线程）           

4) 文件IO模型：
              缓冲区IO（Buffer）： 通用的read、fread等都是以缓冲区的形式
              
              直接IO（Direct）

              内存映射（Memory-Mapped） mmap

              零拷贝(Zero-Copy) sendfile等
```
# 二、 异步IO模型
## 2.1 异步IO概念
```
同步IO：应用程序发起一个IO请求，应用程序不能立刻得到结果，【会一直处于阻塞状态，等待内核完成对IO请求】

       直至内核完成IO请求然后调用返回给应用程序，应用程序解除阻塞往下执行

异步IO：应用程序发起一个IO请求，应用程序不能立刻得到结果，【会直接返回】，而是在内核对IO请求完成之后，通过signal或callback通知应用程序IO完成
```
![](https://img-blog.csdnimg.cn/img_convert/12585c478de719cb808ee57ef10a607e.png)
## 2.2 异步IO API
![](https://img-blog.csdnimg.cn/img_convert/3d067622231160d6bc5eaff35bb067c8.png)
```
Linux Native AIO是Linux支持的原生AIO, 除此之外，还有第三方异步IO库，如libeio（多线程模拟的异步IO）和glibc（异步IO）的AIO；

Linux Native AIO 处理流程：

       1） 应用程序调用io_submit系统调用发起异步IO请求，会向内核IO任务队列add一个异步IO任务，并且直接返回成功

       2） kernel从后台IO任务队列中pop一个IO任务，把处理结果存储在IO任务中

       3） 应用程序调用io_getevents系统调用获取异步IO请求的处理结果，如果IO操作还未完成，返回失败； 否则返回IO操作之后的结果

struct sigevent {
    int                  sigev_notify;       // 信号通知类型 (1) SIGEV_NONE 异步IO完成后，不通知进程 (2) SIGEV_SIGNAL 异步IO请求完成，由信号指定查询处理 (3) SIGEV_THREAD 是定时器到期会自动会创建一个线程
    int                  sigev_signo;        // 信号编号
    union sigval         sigev_value;        // 信号通知携带的数据
    void (*sigev_notify_function)(union sigval);
    pthread_attr_t*      sigev_notify_attributes; 
};

struct aiocb {
    int                  aio_fildes;         // 文件描述符
    offset_t             aio_offset;         // 文件偏移量（文件读写的起始位置, 必须显式指定）
    voliate void*        aio_buf;            // IO buffer
    size_t               aio_nbytes;         // 读写的字节数
    int                  aio_reqprio;        // 优先级
    struct sigevent      aio_sigevent;       // 信号信息
    int                  aio_lio_opcode;     // 操作枚举中一个 读、写、空操作 (1) LIO_READ (2) LIO_WRITE (3) LIO_NOP 
};

--------------------------------------------------------------------------------------------------------------------------
头文件  #include <aio.h>
/*
     作用： 获取异步读、写的或者同步操作完成状态；

     返回值：成功 0 失败 -1 表示aio_error函数本身调用失败  EINPROGRESS：异步读、写或同步操作仍处于等待 ECANCELLED: 请求被取消 其它情况：调用 aio_return返回
*/
int aio_error(const struct aiocb* aiocb);

/*
     作用：read、write只是将当前异步IO请求加入到内核的异步IO任务队列中，不执行实际IO操作
          异步IO操作在等待时，必须确保AIO控制块和数据库缓冲区的稳定，保证对应的内存合法，否则该控制块不能被复用  

     返回值： 成功 0 表示 异步IO加入内核异步IO任务队列中了  失败 -1  加入内核异步IO任务队列失败
*/
int aio_read(struct aiocb* aiocb);

int aio_write(struct aiocb* aiocb);

/*
    作用： 绕过内核缓冲区，异步操作直接将数据持久化写入， 

    参数： 
           op (1) O_DSYNC      类似fdatasync函数  (2) O_SYNC       类似fsync函数

    返回值： 成功 0 失败 -1                 
*/
int aio_fsync(int op, struct aiocb* aiocb);

/*
    作用： 阻塞进程直至异步IO操作完成返回

    参数： list 数组 阻塞等待异步IO数组集  net 数组集的大小  timeout 阻塞等待时间，若为NULL，则一直等待
 
    返回值：成功 0 失败 -1
*/
int aio_suspend(const struct aiocb* const list[], int nent, const struct timespec* timeout);

/*
*/
int aio_cancel(int fd, struct aiocb* aiocb);
```