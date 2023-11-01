# 一、read、write通用文件读写，无论是socket还是文件读写都可以用
```
头文件：
#include<unistd.h>

ssize_t write(int fd, const void *buf, size_t nbytes);

ssize_t read(int fd, void *buf, size_t nbytes);

（1） READ的解释

read函数的详解：

    作用：从文件fd中读取数据，从文件中读取的数据长度为nbytes个字节， 读取的数据存储在缓冲区buff中
  
    返回值： 成功：返回读取的字节数（返回值 > 0） 达到文件尾 （返回值 = 0） 失败：返回 -1

    参数： fd 表示已打卡的文件或设备或socketfd
  
           buff 读取文件数据所存buff的起始地址
 
           nbytes 预计从fd中读取的字节数

read write操作的前提是文件、设备、套接字等都是已经open的状态，否则返回errno

read 本身预计读取的字节数， 内核会维持一个读写位置指针，而这个读写位置指针与标准库中读写位置是不同的，read的读写指针位于内核态，标准库的读写指针位于用户态；

read 读取的返回值的字节数 < 预读取的nbytes原因：
    
    （1） 读常规文件，在已经读到count个字节之前，已达到文件尾；如 预读取长度为100 而距离文件尾只剩50个字节 则read返回只能为50

    （2） 读终端设备文件，通常以行为单位， 读到"/n"的时候就返回了; 

     (3) 从网络上读的话，会受到传输协议的限制、内核缓冲机制的限制，返回值可能也小于预读取的字节数

    （4） 读【常规文件】不管读多少个字节都不会阻塞，一定在有限的时间返回；（不会阻塞）
     
          读【终端输入数据】如果没有收到“\n”，read就会一直陷入阻塞；如果终端输入 > 预读的字节数 其余字节数按照命令行的方式进行解析（会阻塞）

          读【网络上数据包】， 如果没接收到数据，将会一直处于阻塞状态；（会阻塞）

（2） write函数解释
     
     作用：向已打开的设备、文件、套接字中写入buff中缓冲数据，写入的大小nbytes

     返回值：成功：返回写入的字节数 失败：-1 并设置errno

     参数： 同上
  
     write： 写常规文件 通常情形
             
             write返回值 = 预写的字节数 
             
             write返回值 = 0 表示 已经没有任何内容了可以写入
```
# 二、recvmsg、sendmsg通用UDP、TCP读写函数
## 2.1 recvmsg、sendmsg的相关数据结构和API
```
头文件：
#include <sys/socket.h>

ssize_t recvmsg(int sockfd, struct msghdr* msg, int flags);

ssize_t sendmsg(int sockfd, const struct msghdr* msg, int flags);

传递的消息结构：
struct msghdr {
    void*         msg_name;            // socket地址 对于UDP而言需要（无连接所以需要指定） TCP可以设置NULL
    socklen_t     msg_namelen;         // socket地址的长度
    struct iovec* msg_iov;             // 分散的内存块
    int           msg_iovlen;          // 分散内存块的数量
    void*         msg_control;         // 指向辅助数据的起始位置
    socklen_t     msg_controllen;      // 辅助数据的大小
    int           msg_flags;           // 复制函数中的flags参数，并且在调用过程当中更新
};

// 单个IO分散内存块的定义（缓冲区）
struct iovec {
    void *iov_base; // 内存起始地址
    size_t iov_len; // 这块内存的长度
}

// msg_name指向的是struct sockaddr_in
struct sockaddr_in {
    sa_familiy_t    sin_family;      // 地址族 Address Family(AF_INET)  【协议族PF_INET】
    uint16_t        sin_port;        // 16位 TCP、UDP端口号（网络端口号） 【对应主机端口号】
    struct in_addr  sin_addr;        // IP地址（网络IP地址）             【对应主机IP地址】
    char            sin_zero[8];     // 字节对齐
};

struct in_addr {
    In_addr_t       s_addr;          //IP地址
};

// msg_control指向的是struct cmsghdr
struct cmsghdr {
    size_t cmsg_len;                 // 长度
    int    cmsg_level;               // 原始协议级别
    int    cmsg_type;                // 原始协议类型
    unsigned char cmsg_data[];       // 数据
};

（1）msg_iov 和 msg_iovlen 指定输入输出缓冲区数据（即iovec结构类型的数组），类似writev/readv的第二个参数、第三个参数

（2）msg_control msg_controllen 及 msg_name mgs_namelen对于sendmsg是一个值参数 对于recvmsg却是值-结果参数

（3）值传递的flag 和 指针传递的 msg_flags
 
     sendmsg情况下： 忽略msg_flags（不起作用）成员，直接使用flags指定的参数驱动发送处理；

MSG_BCAST：它的返回条件是本数据包作为【链路层广播】 【Target IP 地址是一个广播地址】。
           与 IP_RECVD-STADDR 套接字选项相比，本标志是用于判定一个 UPD 数据包是否发往某个广播地址的更好方法。

MSG_MCAST：它的返回条件是本数据报作为【链路层多播收取】。

MSG_TRUNC：本标志的返回条件是本【数据报被截断】，也就是说，内核预备返回的数据超过进程事先分配的空间（所有 iov_len 成员之和）。

MSG_CTRUNC：本标志的返回条件是本数据报的【辅助数据被截断】，也就是说，内核预备返回的辅助数据超过进程事先分配的空间（msg_controllen）。

MSG_EOR：本标志的返回条件是返回数据结束一个逻辑记录。TCP 不使用本标志，因为它是一个字节流协议。

MSG_OOB：本标志绝不为 TCP 带外数据返回。它用于其他协议族（如 OSI 协议族）。

MSG_NOTIFICATION：本标志由 SCTP 接收者返回，指示读入的消息是一个事先通知，而不是数据消息。
```
## 2.2 涉及的分散读、聚集写
```
#include <sys/uio.h>

ssize_t readv(int fd, const struct iovec *iov, int iovcnt);            // 读的时候 分别填充 iov[i].iov_base 和 iov[i].len

ssize_t writev(int fd, const struct iovec *iov, int iovcnt);
```
# 三、TCP协议套接字的读写 recv/send
```
头文件：
#incldue <sys/types.h>
#include <sys/socket.h>

ssize_t recv(int sockfd, viod *buf, size_t len, int flags);

ssize_t send(int sockfd, const void *buf, size_t len, int flags);

（1）相较于read、write函数而言：只是增加了flags作用，对于数据的读写增加了控制

（2）用于建立了连接的socketfd，也就是包含connect函数且调用成功的进程

（3）send从缓冲区往socketfd对应的文件上写数据， buff为缓冲区的起始地址 len代表缓冲区大小

     recv从socketfd对应的文件上读取数据到buff中，每次预读取的大小为len
```
# 四、UDP协议套接字的读写 recvfrom/sendto
```
头文件：
#include <sys/types.h>
#include <sys/socket.h>

ssize_t recvfrom(int sockfd, void* buf, size_t len, int flags, struct sockaddr* src_addr, socklen_t* addrlen);

ssize_t sendto(int sockfd, const void* buf, size_t len, int flags, const struct sockaddr* dest_addr, socklen_t addrlen);

// flags 这三组函数都是一致的 UDP无连接的所以需要指定其 对端的通信地址

sendto函数想sockfd上写入数据，buf和len参数分别指定写缓冲区的位置和大小，dest_addr参数指定接收端的socket地址，addrlen参数则指定该地址的长度。

recvfrom读取sockfd上的数据，buf和len参数分别指定缓冲区的位置和大小。因为UDP通信没有连接的概念，所以我们读取数据都需要获取发送端的socket地址。

struct  sockaddr {
　　sa_family_t  sa_family;　         //地址族，最常用的是"AF_INET"(IPV4)和"AF_INET6"(IPV6);　
　　char         sa_data[14]；　　    //包含套接字中的目标地址和端口信息;
};
sockaddr的缺陷：sa_data把目标地址和端口信息混在一起了
```
# 五、网络通信 IP地址、Port都必须转化为NBO（Network Bytes Orders网络字节序）
```
主机字节序：可视化的数据都是主机字节序

// 通常的写法如下：
struct sockaddr_in Addr;
bzero(&Addr, sizeof(Addr));     // 初始化
Addr.sin_family = AF_INET;      // 固定（IPV4通信）

// IP地址赋值有三种方式
(1) inet_aton("18.10.5.34", &Addr.sin_addr);                  // 与之对应的将网络地址转化为主机地址 char* str = inet_ntoa(Addr.sin_addr);

(2) Addr.sin_addr.s_addr = inet_addr("18.10.5.34");

(3) Addr.sin_addr.s_addr = htons(INADDR_ANY); 或              // INADDR_ANY随机IP地址
    Addr.sin_addr.s_addr = INADDR_ANY;

// 端口的赋值方式有两种
（1） #define PORT_NUMBER 8888
    Addr.sin_port = htons(PORT_NUMBER);

 (2) 0(随机端口)
    Addr.sin_port = htons(0); 或
    Addr.sin_port = 0;

// 对应port、IP的网络字节序的填写是否为INADDR_ANY、0【随机值】， 取决于socketfd是否为源socket，若为源socket则可以赋值为随机值

目标的IP、Port必须填写设计的IP、Port不能为随机值

NBO network bytes orders 网络字节序（规定为大端字节序） 保持传输的一致性
HBO host    bytes orders 主机字节序（分为大端字节序、小端字节序）         小端字节序意义：逻辑电路都是从内存的低地址开始向高地址方向读取数据，因此小端序效率更高

大端字节序：（更符合人类的行为）
地址增长 ...... 0x1001   0x1002   0x1003   0x1004 ......        【0x1001 低位地址  0x1004 高位地址】
数据存储        12       34       56       78                   【12     数据高位  78     数据低位】

验证大端还是小端字节序
#include <stdio.h>
int main()
{
    int num = 0x12345678;
    char *p = NULL;
    // 取出的是内存中的低位地址
    p = (char*)&num;          
    if (*p == 0x78) {         // 数据位 与 地址位 存储和存放 一致（高位地址存高位数据 低位地址存低位数据） 小同
        printf("little end bytes orders!\n");
    }
    if (*p == 0x12) {         // 低位地址 存储的高位数据 大端字节序
        printf("big end bytes orders!\n");
    }
    printf("%0x\n", *p);
    return 0;
}
```
# 六、用户态的网络缓冲区三种形式（内核态有自己的缓存区）
## 6.1 用户态的网络缓冲区三种形式
```
(1) 固定buff

(2) ringbuff

(3) chainbuff
```
## 6.2 文件IO、网络IO
```
网络IO : NIO BIO IO多路复用 信号驱动  AIO

磁盘（文件）IO： 直接IO（write直接落盘，read从磁盘直接读）、mmap、缓冲区IO（read、write）
```
![磁盘IO三种方式](https://img2018.cnblogs.com/blog/1549062/201907/1549062-20190710112310896-1250527151.png)