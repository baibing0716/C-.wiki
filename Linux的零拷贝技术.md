# 一、普通数据传输

![](https://img-blog.csdnimg.cn/2020101019235290.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzM1NDIzMTU0,size_16,color_FFFFFF,t_70#pic_center)

```
从磁盘文件发送到网卡的流程：
   （1）磁盘文件------------DMA方式---------内核读缓冲区           // DMA direct memory access
    (2) 内核读缓冲区--------CPU拷贝方式-----用户缓冲区（用户进程）  // 读的方式 （由内核态到用户态发生了两次切换）
   （3）用户缓冲区----------CPU拷贝方式-----内核的socket缓冲区     //  写的方式 （由用户态到内核态发生了两次切换）
   （4）内核socket缓冲区----DMA方式---------网卡                  

总结：
     发生了四次的数据拷贝、四次的用户态内核态的切换：
         （1）2DMA + 2CPU拷贝     共计4次拷贝
         （2）read、write各两次   共计4次内核态和用户态的切换
```
# 二、零拷贝技术（IO的优化）
## 2.1 零拷贝实现的方式及使用背景
```
零拷贝的主要任务： 解放CPU（让忙的别的事情），不需要通过CPU的拷贝使得磁盘和网卡直接交换数据

（1） sendfile的方式-------------->直接由内核在自己的黑匣子内操作（infd1 与 outfd2）

（2） mmap + write的方式---------->mmap的方式是将进程的内存空间（用户空间缓冲区）映射到内核的，所有的IO的操作也都是由内核完成的

（3） splice的方式---------------->直接由内核的黑匣子自己操作    (infd1 与 outfd2)

（4） tee的方式------------------->用于在两个pipe间复制数据      (fd[0] 与 fd[1])

零拷贝的应用场景： 只能对数据进行拷贝，而不能对数据进行修改; （数据在磁盘和网卡间直接传递，不仅过CPU）
```
<hr/>

## 2.2 具体的实现方式sendfile
```
// 函数原型：在两个文件描述符之间传递数据（完全在内核中）
#include <sys/sendfile.h>
/*
    作用： 零拷贝最通用的函数，专门为网络上传输文件而设计 
    参数：
           outfd   待写入内容的文件fd
           infd    待读出内容的文件fd
           offset  针对infd的文件流的文件指针的起始地址（NULL的话 为默认位置）
           count   infd与outfd之间传输的字节数
    返回值：
           成功     返回传输的字节数
           失败     -1 并设置errno
*/
ssize_t sendfile(int outfd, int infd, off_t* offset, size_t count);

注意：  infd必须指向真实的文件，不能是socket和管道
       outfd则必须是scoket文件
```
<hr/>

## 2.3 splice函数用于两个文件描述符(其中一个fd是管道)之间移动数据，即零拷贝
```
#include <fcntl.h>
/*
    作用：两个文件描述符之间移动数据，即零拷贝
    参数：
          infd 输入数据的文件fd;  若infd是一个pipe，则offin = NULL, 
                                 若infd是一个socket, 那么offin表示从输入数据流何处读取数据，offin = NULL,则表示从输入数据流的当前偏移位置读入
          outfd 和 offout 与 infd 和 offin是类似的 （输出流）
          len  指定移动数据的长度
          flag 控制数据如何移动
    返回值：
          成功  返回移动字节的数据量; 若返回0，则表示没有数据需要移动 即 若从管道中读取数据，而管道中没有被写入任何数据时
          失败： 返回-1 并设置errno
                 errno:
                       EBADF     参数所指的fd有错误
                       EINVAL    目标文件系统不支持splice，或目标文件以append方式打开，或outfd、infd都不是pipe, 或某个offset参数被用于不支持随机访问的设备（如字符设备）
                       ENOMEM    内存不够
                       ESPIPE    参数infd(或outfd)是pipe fd, 而offin(或offout)不为NULL

flag参数：
        SPLICE_F_MOVE        给内核推荐 按页内存移动数据
        SPLICE_F_NONBLOCK    非阻塞的splice操作
        SPLICE_F_MORE        给内核提示 后序的splice操作将读取更多数据
        SPLICE_F_GIFT        对splice没有效果
*/
ssize_t splice(int infd, off_t* offin, int outfd, off_t* offout, size_t len, unsigned int flags)

注意：
     splice中使用的时候， infd或outfd其中一个必须是pipefd, 且对应的offset必须设置为NULL
```
<hr/>

## 2.4 tee两个fd（两个fd全是pipe）之间传递数据
```
#include <fcntl.h>
/*
      作用： 两个管道fd之间复制数据，零拷贝
      参数：
             infd   管道fd
             outfd  管道fd
             len    复制的字节数
             flag   同splice的flag一致
      返回值：
             成功：返回两个fd之间复制的字节数 若返回0 表示没有复制任何数据
             失败： 返回-1并设置errno 
*/
ssize_t tee(int infd, int outfd, size_t len, unsigned int flags);
注意：
     两个fd必须都是pipefd
```
# 三、实例
## 3.1 sendfile的实例
```
#include <libgen.h>         // contain basename
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <sys/sendfile.h>

int main(int argc, char* argv[])
{
    if (argc < 3) {
        printf("usage: %s IP Address Port Number filename\n", basename(argv[0]));
        return 1;
    }
    const char* IP = argv[1];
    int port = atoi(argv[2]);
    const char* filename = argv[3];
    printf("filename: %s", filename);

    int filefd = open(filename, O_RDONLY);
    assert(filefd > 0);
    struct stat stat_buff;
    fstat(filefd, &stat_buff);

    struct sockaddr_in svraddr;
    bzero(&svraddr, sizeof(svraddr));
    svraddr.sin_family = AF_INET;
    inet_pton(AF_INET, IP, &svraddr.sin_addr);
    svraddr.sin_port = htons(port);

    int sockfd = socket(PF_INET, SOCK_STREAM, 0);
    assert(sockfd >= 0);

    int ret = bind(sockfd, (struct sockaddr*)&svraddr, sizeof(svraddr));
    assert(ret != -1);

    ret = listen(sockfd, 5);
    assert(ret != -1);

    struct sockaddr_in cltaddr;
    socklen_t cltaddrLen = sizeof(cltaddr);
    int connectfd = accept(sockfd, (struct sockaddr*)&cltaddr, &cltaddrLen);
    if (connectfd < 0) {
        printf("errno is %d\n", errno);
    } else {
        ret = sendfile(connectfd, filefd, NULL, stat_buff.st_size);
        if (ret < 0) {
            printf("sendfile call failed errno = %d\n", errno);
        }
        close(connectfd);
    }
    close(filefd);
    close(sockfd);
    return 0;

}
```
## 3.2 splice函数实现一个零拷贝的回射服务器，将客户端的数据原样返回给客户端
```
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <errno.h>
#include <fcntl.h>
    if (argc < 3) {
        printf("usage: %s IP Address Port Number filename\n", basename(argv[0]));
        return 1;
    }
    const char* IP = argv[1];
    int port = atoi(argv[2]);

    struct sockaddr_in svraddr;
    bzero(&svraddr, sizeof(svraddr));
    svraddr.sin_family = AF_INET;
    inet_pton(AF_INET, IP, &svraddr.sin_addr);
    svraddr.sin_port = htons(port);

    int sockfd = socket(PF_INET, SOCK_STREAM, 0);
    assert(sockfd >= 0);

    int ret = bind(sockfd, (struct sockaddr*)&svraddr, sizeof(svraddr));
    assert(ret != -1);

    ret = listen(sockfd, 5);
    assert(ret != -1);

    struct sockaddr_in cltaddr;
    socklen_t cltaddrLen = sizeof(cltaddr);
    int connectfd = accept(sockfd, (struct sockaddr*)&cltaddr, &cltaddrLen);
    if (connectfd < 0) {
        printf("errno is %d\n", errno);
    } else {
        int fd[2];
        assert( ret != -1);
        ret = pipe(fd);
        ret = splice(connectfd, NULL, fd[1], NULL, 32768, SPLICE_F_MORE | SPLICE_F_MOVE);
        assert(ret != -1);
        ret = splice(fd[0], NULL, connectfd, NULL, 32768, SPLICE_F_MORE | SPLICE_F_MOVE);
        assert(ret != -1);
        close(connectfd);
    }
    close(sockfd);
    return 0;
}
```
## 3.3 tee程序实现
```
#include <assert.h>
#include <stdio.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <fcntl.h>

int main(int argc, char* argv[])
{
    if (argc != 2) {
        printf("usage: %s <file>\n", argv[0]);
        return 1;
    }
    int fd = open(argv[1], O_CREAT | O_WRONLY | O_TRUNC, 0666);
    assert(fd > 0);
 
    int pipefd1[2];
    int ret = pipe(pipefd1);
    assert(ret != -1);

    int pipefd2[2];
    ret = pipe(pipefd2);
    assert(ret != -1);

    ret = splice(STDIN_FILENO, NULL, pipefd1[1], NULL, 32768, SPLICE_F_MORE | SPLICE_F_MOVE);
    assert(ret != -1);
    ret = tee(pipefd1[0], pipefd2[1], 32768, SPLICE_F_NONBLOCK);
    assert(ret != -1);
    ret = splice(pipefd2[0], NULL, fd, NULL, 32768, SPLICE_F_MORE | SPLICE_F_MOVE);
    assert(ret != -1);
    ret = splice(pipefd1[0], NULL, STDOUT_FILENO, NULL, 32768, SPLICE_F_MORE | SPLICE_F_MOVE);
    assert(ret != -1);

    close(fd);
    close(pipefd1[0]);
    close(pipefd1[1]);
    close(pipefd2[0]);
    close(pipefd2[1]);
    return 0;
}
```