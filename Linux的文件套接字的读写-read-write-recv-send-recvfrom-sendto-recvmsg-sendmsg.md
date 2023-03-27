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

```
头文件：
#include <sys/socket.h>

ssize_t recvmsg(int sockfd, struct msghdr* msg, int flags);

ssize_t sendmsg(int sockfd, struct msghdr* msg, int flags);


```

# 三、TCP协议套接字的读写 recv/send
```
头文件：
#incldue <sys/types.h>
#include <sys/socket.h>

ssize_t recv(int sockfd, viod *buf, size_t len, int flags);

ssize_t send(int sockfd, const void *buf, size_t len, int flags);

```
# 四、UDP协议套接字的读写 recvfrom/sendto
```
头文件：
#include <sys/types.h>
#include <sys/socket.h>

ssize_t recvfrom(int sockfd, void* buf, size_t len, int flags, struct sockaddr* src_addr, socklen_t* addrlen);

ssize_t sendto(int sockfd, const void* buf, size_t len, int flags, const struct sockaddr* dest_addr, socklen_t addrlen);
```

