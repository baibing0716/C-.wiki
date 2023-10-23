# 一、IO多路复用
## 1.1 IO多路复用的概念
```
IO多路复用： 一个线程检测多个IO的读写操作

网络IO阻塞发生的位置： （1）recv期间 内核等待数据的到来  （2）等待从内核态到用户态的数据拷贝
```
## 1.2 IO读写、阻塞IO、非阻塞IO、同步、异步
```
IO读写： user的read、write实际依赖于kernel的read、write

read():  把内核缓存区的数据 copy  用户缓存区
write(): 把用户缓冲区的数据 copy  内核缓存区

网卡的数据与内核缓冲区的数据读写是通过OS的kernel完成的

物理网卡----->NIC(sk_buffer)------->内核协议栈-------->VFS--------->APP
```
<hr/>

```
阻塞IO概念： 内核缓存区数据未ready, 用户发起read操作，则会产生==等待==直至内核缓存区数据完整后才会解除阻塞

非阻塞IO概念：即使内核缓存区数据未ready, 用户发起read操作，则会==立即返回==

同步概念：A主动发起请求，A主动等待这个return，一但调用就必须有返回值; (同一个对象发起请求 同一个对象等待接受)

异步概念：A主动发起请求然后立即返回，没有返回结果; B处理完成后通过回调、事件通知等机制通知调用者A (A发送request出去就没事了，B通过回调、事件等机制通知A请求的结果)

解决阻塞方案：是因为几乎所有系统提供的IO接口都是阻塞的；
     
      解决阻塞的纵向方式： 设置接口为非阻塞的, 方式通过fcntl、ioctl设置
      
      解决阻塞的横向方式： 多线程的方式，每一个阻塞IO由一个线程去处理

解决同步引入资源竞争：多线程或多进程的保护共享资源

      解决的手段：采用一些锁的机制、信号量
 
      解决本质： 原子操作（就是一组指令认为是一个操作）

使用异步手段：高效的处理多个任务（任务解耦分布处理）

      解决的手段：信号、事件通知、回调函数
```
<hr/>

## 1.3 网络演变历程
```
网络IO演变过程                               网络模型演变过程
--------------------------------        --------------------------------   
同步阻塞BIO                              基于线程的架构模型(1个connfd1个线程)                                        Thread_Based

同步非阻塞NIO                            基于单Reactor单线程模型(1个Reactor既处理IO的send、recv、accept、业务处理)    Single-Reactor

IO多路复用(select、pool、epool)          基于单Reactor线程池模型(1个Reactor处理IO的accept send recv, 线程池负责业务处理)

信号驱动式IO                             多Reactor多线程模型(Main Reactor负责IO的accpet Sub Reactor负责send recv, 线程池负责业务处理)

异步IO(AIO)                              多Reactor多进程模型(相较于上面Main Sub Reactor是由fork实现的)
--------------------------------        --------------------------------
```
## 1.4 同步阻塞的IO
### 1.4.1 同步阻塞IO的框架
```
// 用户进程调用类似read的函数，用户进程会陷入阻塞(内核缓存区数据还没有ready);
int listenfd = socket(AF_INET, SOCK_STREAM, 0);                               # 一般为server端的监听套接字

bind(listenfd, (struct sockaddr*)&myAddr, sizeof(myAddr));                    # server端的listenfd 与 myAddr进行绑定

listen(listenfd, 5);

int cltfd = accept(listenfd, (struct sockaddr*)&cltAddr, &cltaAddrLen);       # accept函数返回 新连接的cltfd 通过出参获取新连接cltfd对应IP、Port等信息

recv(cltfd, buff, 256, 0);                                                    # recv类read的函数
```
### 1.4.2 同步阻塞IO的优缺点
```
优点：
     （1）可以实现客户端、服务端通信
       
     （2）开发简单，因为accpet、recv函数都是阻塞，为服务多个clt请求，新的连接创建一个线程去处理即可阻塞的时候，仅仅只是线程挂起，并不消耗CPU资源
缺点：
     （1）支持并发的client连接数比较少，因为系统内存资源有限，一个线程占4K（内存大小8G、16G等）

     （2）每新到一个IO请求, 都需要pthread_create一个线程， 创建线程太多，内存消耗大，高并发下系统开销大，多线程之间context切换频繁    
思考：
     如何解决同步阻塞的缺点？将send、recv函数变成非阻塞的方式，非阻塞的方式解决了每到一个新IO请求时需要pthread_create的问题
```
## 1.5 同步非阻塞的IO
### 1.5.1 同步非阻塞IO框架
```
int listenfd = socket(AF_INET, SOCK_STREAM, 0);                                    # (2) int listenfd = socket(AF_INET, SOCK_NONBLOCK, 0);  不常用 不灵活

bind(listenfd, (struct sockaddr*)&myAddr, sizeof(myAddr));                         

listen(listenfd, 5);

ioctl(listenfd, FIONBIO, 1);                                                       # (1) 设置server端的listenfd为非阻塞IO

int cltfd = accept(listenfd, (struct sockaddr*)&cltAddr, &cltaAddrLen);

ioctl(cltfd, FIONBIO, 1);                                                          # 设置新连接的cilent端的cltfd为非阻塞IO

#ifdef SOCKIO_NONBLOCK                                                             # (3) 设置server端的listenfd为非阻塞IO
    int blockflag = fcntl(sockfd, F_GETFL, 0);
    blockflag |= O_NONBLOCK;
    fcntl(sockfd, F_SETFL, blockflag);
#endif

while (1) {
    for (fd : fdset) {                                     
       recv(fd, buf, 256, 0);
    }
}
```
### 1.5.2 同步非阻塞的优缺点
```
优点：
     非阻塞 send、recv均不阻塞，发生在第一个间断内核发送recvfrom立即返回（EWOULDBLOCK）

     规避了同步阻塞模式解决了需要创建多线程去处理多个IO请求，只需要一个线程就可以管理多个client连接

缺点：
     假定现有10K个客户端连接，但实际发送data的客户端仅仅只有1个, 为了get 1个客户端send data，但user需要循环向内核发生10K个recv的系统调用，其中9999次请求无效，浪费CPU资源（客户端连接数多，活跃客户端【实际发送请求】数比较少）
     需要9999次空跑，需要9999次从用户态切换到内核态； （主动询问内核--->通过系统调用）

思考：
     如何解决客户端连接数多，活跃客户端【实际发送请求】数比较少? 

     内核提供接口：把10K的客户端cltfd连接传入内核, 在内核中遍历, 若没有data则一直陷入阻塞, 一旦有数据此接口解除该fd阻塞并将该fd对应的所有数据都返回, 遍历的过程交给内核去做; 

     解决问题：同步非阻塞的==空跑问题==、==多次user kernel切换==
```
## 1.6 IO多路复用实现原理
```
IO多路复用 建立在内核提供的多路分离的接口基础上，使用接口函数可以避免同步非阻塞IO模型中轮询等待问题，即一次性将N个client端的socket连接传入内核然后阻塞，交由内核去等待轮询，当某一个或若干个socket连接有事件发生时，解除阻塞并返回事件列表; 【用户进程】只需要循环遍历【处理有事件发生的socket连接】。可避免空跑、多次的user kernel切换。（user被动等通知----->内核发送通知）

IO多路复用实现的方式： 
    （1）select
    （2）poll
    （3）epoll
```
## 1.7 涉及的一些常用API
```
#include <sys/socket.h>
/*
  作用：通过client的sockaddr和addrlen获取是谁在连服务端
  参数：listenfd   socket函数返回的
        cltaddr    客户端地址（如果客户端调用则为serveraddr）
        cltaddrlen 客户端地址长度（如果客户端调用则为serveraddrlen）      
  返回值： 成功0 失败-1
*/
int getpeername(int listenfd, (struct sockaddr*)cltaddr, int* cltaddrlen);

#include<unistd.h>
/*
  作用：获取当前计算机名称（字符串）
  参数：hostname 主机名出参
        size     字符串长度
  返回值： 成功0 失败-1
*/
int gethostname(char* hostname, size_t size);                            # 对等函数 int sethostname(const char* hostname, size_t size);  hostname为出参

-----------------------------------------------------------------------------------------------------------
#include <arpa/inet.h>

typedef uint32_t in_addr_t;
struct in_addr {
    in_addr_t s_addr;
};

in_addr_t inet_addr(const char* strptr);                                 # 返回in_addr_t类型 输入字符串(serveraddr.sin_addr.s_addr = inet_addr("192.168.1.1"))

####################
int   inet_aton(const char* cp, struct in_addr* inp);                    # 入参字符串类型 出参in_addr_t类型 (1)

char* inet_ntoa(struct in_addr in);                                      # 返回字符串格式 入参in_addr_t类型 (I)
####################

####################
const char* inet_ntop(int af, const void *src, char *buffer, socklen_t bufflen); # af表示协议族 一般为AF_INET  src一般为in_addr_t类型 buffer不能为NULL

      int   inet_pton(int af, const char *src, void *buffer);                    # af同上 src一般为192.168.1.1 出参为buffer一般为in_addr_t类型
####################
-----------------------------------------------------------------------------------------------------------
```
# 二、select-----跨平台
## 2.1 select函数的介绍
```
#include <sys/select.h>
#include <sys/time.h>
#include <sys/type.h>
#include <unistd.h>

#define FD_SETSIZE 1024                                             // 在标准库文件中定义 /usr/include/linux/posix_types.h
#define NFDBITS (8 * sizeof(unsigned long))
#define __FDSET_LONGS (FD_SETSIZE / NFDBITS)

//fd_set集合 保存了相关的socket事件
typedef struct {
    unsigned long fd_bits[__FDSET_LONGS];
}fd_set;

// select本身是一个阻塞函数
/*
   作用：内核处理所有连接数，返回给用户有事件发生的事件列表; (一个程序监听多个fd, 把活跃的fd【有IO操作的】返回给用户)
   参数：
        maxfd           单个进程所打开fd是有限制的 由宏FD_SETSIZE限定
        readset         读取事件列表
        writeset        写入事件列表
        exceptset       异常事件列表
        timeout         超时时间
   返回值：
        失败：  -1
        成功：  FD_ISSET(listenfd, 哪一类事件)  // 判断属于
        0：     超时
*/
int select(int maxfd, fd_set* readset, fd_set* writeset, fd_set* exceptset, struct timeval* timeout);

FD_ZERO(fd_set* fdset);                      // 清空集合
FD_SET(int fd, fd_set* fdset);               // 将fd加入指定的集合（add ）
FD_ISSET(int fd, fd_set* fdset);             // 判断fd是否属于指定的集合
FD_CLR(int fd, fd_set* fdset);               // 将fd从指定的集合中删除
```
## 2.2 select函数的详解
```
select函数解决问题：一个program监听多个fd，select内核本身实现了计数【有几个IO事件发生】, 把计数【有几个IO事件发生】传递给用户，用户去轮询判断是哪类事件处理。

select函数带来的问题： 时间复杂度O(n), 实际活跃的fd越多，所消耗的时间越长。

select函数执行流程：
      (1) 把user的fd_set（注册的事件集合）copy到kernel;

      (2) 遍历所有的fd文件，并将当前进程挂到每个fd的等待队列中，当某个fd文件设备收到消息后，会唤醒设备等待队列上睡眠的进程，那么当前进程就会被唤醒

      (3) 如果遍历完所有的fd没有I/O事件，则当前进程进入睡眠，当有某个fd文件有I/O事件或当前进程睡眠超时后，当前进程重新唤醒再次遍历所有fd文件

              用户线程                               内核
                 |                                    |
               监视socket                             |
                 |----------------select--------------|
                 |                                    |
               线程阻塞                            等待数据到达
                 |                                    |
                 <---------------socket可读------------
                 ---------------read请求-------------->                                                    
                 |                                    |
                 |                                 数据拷贝
                 |                                    |
                 <--------------read完成---------------
                 |                                    |                
select函数的缺点：
     （1）单个进程打开fd是有限制，通过FD_SETSIZE设置，默认1024;                                         # 在标准库文件中定义 /usr/include/linux/posix_types.h
      
     （2）每次调用select之前，都需要将之前参数进行重新设定，耗时，降低性能                                # select调用之前 参数reset

          每次调用select, 需要将user的fdset copy 到 kernel, fd多的时候资源消耗大;                       # fd的copy

          每次调用select, 还需要将当前进程 加入 所有监视的socket的等待队列, 每次唤醒都需要从等待队列中移除  # 进程加入等待队列，唤醒从等待队列中移除

     （3）进程被唤醒后，用户程序并不知道哪些socket收到数据，还需要重新遍历                                 # 唤醒后 还需要重新遍历

select的timeout参数解释：
     struct timeval {
               long    tv_sec;         /* seconds */
               long    tv_usec;        /* microseconds */
     };
     (i)  timeout == NULL;                            select函数一直处于阻塞态，直至被监视的fdset中某个fd或若干个fd发生了变化; 

     (ii) timeout.tv_sec = 0, timeout.tv_usec = 0;    select函数被设置成非阻塞函数，fdset中fd没有变化，返回0，有变化，返回对应fd；

     (iii) timeout > 0                                select在timeout设定时间内阻塞，时间内有fd变化返回，返回对应fd; 达到时间，fd无变化,返回-1;

总结：内核本质上维持了bitmap[size],若其中某个fd发生变化，则置1，并返回有多少个位被置1了;
```
<hr/>

## 2.3 select编程的框架(server端)
```
struct sockaddr_in svraddr, cltaddr;
listenfd = Socket(AF_INTE, SOCK_STREAM, 0);

bzero(&svraddr, sizeof(svraddr));
svraddr.sin_family = AF_INET;
svraddr.sin_port   = htons(NET_PORT);
svraddr.sin_addr.s_addr = htonl(INADDR_ANY);

Bind(listenfd, (struct sockaddr*)&svraddr, sizeof(svraddr));

Listen(listenfd, BACK_LOG);

----------------------------------------------------------------
fd_set rfds, rset;
FD_ZERO(&rfds);
FD_SET(sockfd, &rfds);

int maxfd = sockfd;
int clientfd = 0;

while (1) {  // master

	rset = rfds;
	
	int nready = select(maxfd+1, &rset, NULL, NULL, NULL);

	if (FD_ISSET(sockfd, &rset)) { //

		clientfd = accept(sockfd, (struct sockaddr*)&clientaddr, &len);
		printf("accept: %d\n", clientfd);

		FD_SET(clientfd, &rfds);
		if (clientfd > maxfd) maxfd = clientfd;

		if (-- nready == 0) continue;
	}

	int i = 0;
	for (i = sockfd+1; i <= maxfd;i ++) {
		if (FD_ISSET(i, &rset)) {

			char buffer[BUFFER_LENGTH] = {0};
			int ret = recv(clientfd, buffer, BUFFER_LENGTH, 0);
			if (ret == 0) {
				close(clientfd);
				break; 
			}
			printf("ret: %d, buffer: %s\n", ret, buffer);
			send(clientfd, buffer, ret, 0);	
		}
	}	
}
```
# 三、poll的机制
## 3.1 poll的数据结构和API
```
poll底层数据结构是链表，因此没有maxfd的限制

#include<poll.h>

int poll(struct pollfd *fds, nfds_t nfds, int timeout);                     # 参数1 2 理解成一个动态数组 参数3 类型位int -1 永久阻塞 0 立即返回

struct pollfd {
    int   fd;         
    short events;     // 请求事件
    short revents;    // 就绪事件
};
```
## 3.2 poll实例
```
struct pollfd fds[POLL_SIZE] = {0};
fds[sockfd].fd = sockfd;
fds[sockfd].events = POLLIN;

int maxfd = sockfd;
int clientfd = 0;

while (1) {
	int nready = poll(fds, maxfd+1, -1);
	if (fds[sockfd].revents & POLLIN) {
		clientfd = accept(sockfd, (struct sockaddr*)&clientaddr, &len);
		printf("accept: %d\n", clientfd);
		fds[clientfd].fd = clientfd;
		fds[clientfd].events = POLLIN;
		if (clientfd > maxfd) maxfd = clientfd;
		if (-- nready == 0) continue;
		
	}	
	// 处理客户端IO
	for (int i = 0;i <= maxfd;i ++) {
		if (fds[i].revents & POLLIN) {
			char buffer[BUFFER_LENGTH] = {0};
			int ret = recv(clientfd, buffer, BUFFER_LENGTH, 0);
			if (ret == 0) {
				fds[clientfd].fd = -1;
				fds[clientfd].events = 0;
				
				close(clientfd);
				break; 
			}
			printf("ret: %d, buffer: %s\n", ret, buffer);			
			send(clientfd, buffer, ret, 0);
		}
	}
}
```
# 四、epoll的机制
## 4.1 epoll的ET（edge trigger）和LT（level trigger）
```
socket的IO读写的状态： 
（1） 可读          socket上有数据

（2）不可读         socket上已经没有数据了

（3）可写           socket上有空间可写

（4）不可写         socket上没有空间可写

LT模式：水平触发机制【一个事件只要有就会一直触发. 不仅支持阻塞fd也支持非阻塞fd】    换言之：缓冲区中只要有数据就会触发;

ET模式：边缘触发机制【只有一个事件从无到有才会触发. 只支持非阻塞fd, 高速工作模式】  换言之：只有新数据到来就会触发，不管缓冲区中是否有数据;

LT模式的应用场景： buffer一次可以读完 就用LT模式（传输的包小）

ET模式的应用场景： buffer一次读不完  采用ET模式（传输的包大 循环读、减少了epoll的系统调用）

ET模式写法：(所有fd必须是非阻塞的)

        while (clientfd < 0)  {
            clientfd = accept(sockfd, (struct sockaddr*)&clientaddr, &clientlen);
        }

        while (ret > 0) {
            ret = recv(clientfd, buff, len, 0);
        }

LT模式写法：

       clientfd = accept(sockfd, (struct sockaddr*)&clientaddr, &clientlen);
       ret = recv(clientfd, buff, len, 0);

ev.events = EPOLLIN;                          // 读 LT模式（默认）

ev.events = EPOLLIN | EPOLLET;                // 读 ET模式
```
## 4.2 epoll中涉及的数据结构
```
typedef union epoll_data {                    // epoll_data_t是一个联合体 
   void        *ptr;
   int          fd;
   uint32_t     u32;
   uint64_t     u64;
} epoll_data_t;

struct epoll_event {
   uint32_t     events;      /* Epoll events */
   epoll_data_t data;        /* User data variable */
};
```
## 4.3 epoll的API
```
头文件 #include <sys/epoll.h>
/*
     作用： 创建一个epoll实例对象
     参数： size只要设的 > 0即可
     返回值：成功 返回非负epollfd 失败：-1
*/
int epoll_create(int size);                                                  // size > 0 即可，随便设一个大于0的数就可以 没有实际意义


/*
     参数：epfd: epoll_create函数的返回值 
           
           op:   EPOLL_CTL_ADD(增) 在epfd引用的epoll对象实例注册目标文件描述符fd（第三个参数），并将注册的fd和event进行关联（参数3、4进行关联）

                 EPOLL_CTL_MOD(改) 更改与fd相关联的事件events(更改的是events)

                 EPOLL_CTL_DEL(删) 在epfd引用的poll对象实例删除目标文件描述符fd(第三个参数), event(参数4)此时已经被忽略，可以设置NULL，参数4没有了意义

           fd：  fd和event是key-value的组合
           event->events成员见下面详解

     返回值： 成功 0 失败 -1
*/
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);                   // fd 和 event 是一种key-value形式 event和fd进行了绑定
----------------------------------------------------------------------------------------------------------------------------------------------------
struct epoll_event ev;
ev.events = EPOLLIN | EPOLLEXCLUSIVE;                                                 // 这个事件成员是一个位掩码，由以下零个或多个可用事件类型一起OR组成
ev.data.fd = serverfd;                                                                

问题1： 为什么data的联合体中要用fd这个字段？   原因：网络编程中服务端serverfd相当于酒店迎宾者，需要对accept进来的各个客户端IO（用户），每个客户端网络连接都创建一个独立的cltfd（1V1服务 1个cltfd服务一个客户端连接），而ev.data采用联合体fd字段是【迎宾者角色】

问题2： 为什么ev.data.fd = serverfd?          原因：event【参数4】和fd【参数3】是绑定的关系，需要fd监测ev.events事件掩码

EPOLLIN:  关联的fd是用于读     通常迎宾者【serverfd是监测角色，读取cltfd的事件】关联fd即serverfd

EPOLLOUT: 关联的fd是用于写     如果服务端需要回写给cltfd，则需要设置

----------------------------------------------------------------------------------------------------------------------------------------------------
/*
   作用： 等待epfd对象实例上引用的事件，指定一次最多返回多少事件（maxevents）， timeout同poll一致

   参数： epfd epoll_create创建对象实例

          events 事件列表                        # 参数2 3相对于一个数组

          maxevents 事件列表中事件个数最大值
      
          timeout 超时时间
  返回值： 成功 nready (nready < maxevents)即就绪的fd数量
           0   在指定timeout没有fd准备好
           -1  失败
*/
int epoll_wait(int epfd, struct epoll_event* events, int maxevents, int timeout);
```
## 4.4 epoll实例
```
int epfd = epoll_create(1);//1000  //list

struct epoll_event ev;
ev.events = EPOLLIN;
ev.data.fd = sockfd;

epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &ev); //

struct epoll_event events[1024] = {0};

while (1) {  // mainloop

	int nready = epoll_wait(epfd, events, 1024, -1); 
	if (nready < 0) continue;
	int i = 0;
	for (i = 0;i < nready;i ++) {
		int connfd = events[i].data.fd;
		if (sockfd == connfd) { // accept			
			int clientfd = accept(sockfd, (struct sockaddr*)&clientaddr, &len);
			if (clientfd <= 0) {
				continue;
			}
			//printf(" clientfd: %d\n", clientfd);
			
			ev.events = EPOLLIN | EPOLLET;
			ev.data.fd = clientfd;
			epoll_ctl(epfd, EPOLL_CTL_ADD, clientfd, &ev);
			
		} else if (events[i].events & EPOLLIN) {
			char buffer[1024] = {0};
                        /*
                        short len = 0;
                        recv(connfd, buffer, 2, 0);          // 假定包头的长度定义占2个字节
                        len = ntohs(len);                    // 知道包的长度后 下次读取直接读取包长度即可
                        */
			int n = recv(connfd, buffer, 1024, 0);
			if (n > 0) {
				//printf("recv : %s\n", buffer);
				send(connfd, buffer, n, 0);
			} else if (n == 0) {                         // n == 0 客户端断开  n < 0 recv失败
				//printf("close\n");
				epoll_ctl(epfd, EPOLL_CTL_DEL, connfd, NULL);			
				close(connfd);			
			}			
		}		
	}
}

```