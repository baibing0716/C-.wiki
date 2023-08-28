# 一、信号概述
## 1.1 信号的概念
```
信号是一种用于IPC通信、异常处理的机制，是由OS发出，发向进程或线程的一种异步通知，通知该进程或线程某种事情的发生，进程或线程需对通知做出相应的处理

```
## 1.2 信号的作用
```
（1）IPC通信：  进程之间进行通信；如 某个进程完成某项工作，可以向另一个进程发送SIGUSR1信号，通知下一步的操作

（2）异常：     处理程序异常情况；如 除数为0，访问未分配的内存，系统会向该进程SIGSEGV或SIGFPE信号，用于处理异常情况

（3）系统调试： 信号用于程序调试；如程序在运行时，可以向进程发送SIGUSR2信号，用于打印程序的状态信息等
```
## 1.3 信号的分类编号
```
信号编号为0的信号，用于检测pid所指定的进程是否存在

kill - l      ## shell 命令查看当前OS支持的信号

从实时性方面分类如下：

1) 非实时信号 【1, 31】

2) 实时信号  【32,64】 
        
          SIGUSR1和SIGUSR2系统给用户提供的两个实时信号

          内核对实时信号采取队列式管理： 【情形1】将某一个实时信号多次发送给一个进程，那么将会多次传递给进程此信号； 如果是非实时信号，只会传递一次

          实时信号的传递顺序：假定多个不同实时信号处于等待状态，那么优先传递的是【信号编号最小的信号】

          当发送实时信号时可以通过信号处理函数传递数据【int值或指针值】，接收信号的进程在信号处理函数中Get                                                          
          
从可靠性方面分类如下：

1）可靠信号：   【信号不会丢失即使多次发送】        【支持排队】

2）不可靠信号： 【信号在Deliver的过程中可能会丢失】 【不支持排队】
```
## 1.4 PCB块中相关signal的内容
```
struct task_struct {
    // ...
    struct signal_struct*    signal;                       // 指向进程的信号描述符指针
    struct sighand_struct*   sighand;                      // 指向进程的信号处理的函数的描述符指针
    sigset_t                 blocked, real_blocked;
    sigset_t                 saved_sigmask;
    struct sigpending        pending;                      // 挂起的信号

    unsigned long            sas_ss_sp;
    size_t                   sas_ss_size;
    unsigned                 sas_ss_flags;

    struct callback_head*    task_works;
    struct audit_context*    audit_context;
    // ...
};
```
## 1.5 信号掩码、等待信号集、信号产生的原因、进程对信号处理方式
```
（1）信号掩码： kernel为每个进程维护了一个信号掩码；当进程收到一个属于信号掩码中定义的信号时，该信号将会被内核阻塞，

               无法传递给进程进行处理，直到该信号从信号掩码中掩码中移除，内核才会把信号传递给进程得以处理；

              （简言之：kernel为每个进程维护一个信号掩码列表，若从信号掩码中将信号移除，进程才能够处理该信号）

（2）等待信号集： 等待信号集仅仅是一个掩码（位数组），该掩码数组【等待信号集】只能表名一个信号是否发生，不能表示其发生的次数；

               如果同一个信号在阻塞状态下发生了多次，那么将会记录在等待信号集中，之后只会传递一次，这是标准信号的缺点之一；

（3）信号产生的原因：（I）硬件异常： 硬件异常的错误会通知内核，内核会发送信号给相关的进程；

                    （II）终端异常：CTRL+C组合键产生中断信号SIGINT，阻止终端运行的前台程序

                                   CTRL+Z组合键产生暂停信号SIGSTOP, 暂停终端运行的前台程序

                    （III）进程使用kill函数或终端调用kill命令 （涉及权限问题）

                    （IV） 软件中断： 触发了某种软件条件（进程设置的定时器超时、进程执行CPU时间超限、进程的子进程退出等情况）

（4）信号处理： 当信号到达进程后 （I） Ignore SIGSTOP和SIGKILL是不能被忽略，原因：这两种信号向kernel和root提供了使得进程终止或停止的可靠方法

                               （II）Catch  进程执行自定义的信号处理函数
                                
                               （III）default 每一种信号kernel都有对应的默认处理方式（通常是 终止该进程）
```
# 二、信号【OS】send、【进程】receive
```
头文件 
#include <signal.h>
#include <sys/types.h>

kill [-信号名称] 进程PID             ## 命令行形式发送信号 如 kill -SIGINT 123

编程OS发送信号:
--------------------------------------------------------------------------------------------
/*
    若signo = 0, 则可以检测指定PID的进程的是否存在
   
    > 0     信号signo将发送到指定的进程

    = 0     信号signo将发送到当前进程组的每个进程（当前进程所在组的每个进程）

    = -1    信号signo将发送到当前进程有权限发送信号的每个进程(1号进程init除外)

    < -1    信号signo发送到ID为-PID的进程组的每个进程（指定-PID进程组的的每个进程）
*/
int kill(pid_t pid, int signo);     // 向进程pid发送信号编号为signo的信号

int raise(int signo);               // 向自身进程发送信号编号为signo的信号     ======= kill(getpid(), signo)

int pthread_kill(pthread_t tid, int signo);    //向线程发送信号编号为signo的信号

int sigwait(const sigset_t* set, int* sig);    // 阻塞（处于等待的一个或多个）信号，另一个信号到达是唤醒

/*
    作用：该进程设置一个定时器，当时间到达给进程发送一个SIGALARM信号【不能循环触发，若想实现循环触发，在SIGALRM信号处理函数中再次调用alarm()函数】

    参数： seconds = 0， 取消之前设置的alarm闹钟

          seconds > 0;   当达到seconds再触发SIGALARM信号

    返回值： 0 或 返回上一个alarm执行时剩余的秒数
*/
unsigned int alarm(unsigned int seconds);     // 向进程发送SIGALRM信号（定时器） 单位s秒

int pause();                                  // 使得进程进入【暂停状态】，直到捕获一个信号，执行了信号处理函数并从该信号处理函数返回，pause才会返回

void abort();                                 // 使得进程进入【终止状态】, 会生成一个核心转储文件，原理：kernel发送SIGABRT信号给进程，使得进程终止，并生成核心转储文件

解释：
（1） SIGABRT信号无论Block或Ignore，abort()调用都不会受到影响，总会终止进程

 (2)  alarm的理解示例

        定时5s                闹钟被reset为4s后执行
 （I）  alarm(5)---->经过3s---->alarm(4)----->经过4s------->发送SIGALRM信号，进程收到信号，执行默认动作（终止进程）
        返回0                  返回2

 （II） 定时5s                闹钟被reset为4s后执行        闹钟被取消
        alarm(5)---->经过3s---->alarm(4)----->经过3s------->alarm(0)
        返回0                   返回2                       返回1
--------------------------------------------------------------------------------------------

编程进程处理信号：（将信号和信号处理函数进行绑定）
--------------------------------------------------------------------------------------------
/*
   handler: 函数指针，指向信号处理函数（传递一个int类型值）
   signo：  注册的信号编号
   signal： 函数返回是一个函数指针，指向之前注册的信号处理函数，如果注册信号处理函数失败，则返回SIG_ERR
*/
void (*signal(int signo, void(*handler)(int)))(int);

/*
   signo:  除了SIGKILL和SIGSTOP之外的信号
   act:    新的信号处理函数和信号处理选项， 入参 新的信号处理方式 若NULL，则沿用旧的信号处理方式
   oldact: 旧的信号处理函数和信号处理选项， 出参 旧的信号处理方式 若NULL，则不需要保存旧的信号处理方式
   成功： 0   失败： -1
*/
int sigaction(int signo, const struct sigaction* act, struct sigaction* oldact);

/*
    【作用：发送信号的系统调用，主要针对实时信号，可以携带参数与sigaction函数配合使用，sa_flags设置为SA_SIGINFO】
    pid: 把信号发送给哪个进程
    sig：发送的信号编号
    val：发送信号时携带的数据
*/
int sigqueue(pid_t pid, int sig, const union sigval val);  
--------------------------------------------------------------------------------------------
// 信号集合
typedef union sigval {
   int   sival_int;              // 是一个整型值
   void* sival_ptr;              // 是一个void* 类型的指针
}sigval_t;

#define _SIGSET_NWORDS (1024 / 8 * sizeof(unsigned long int))

typedef struct {
    unsigned long int __val[_SIGSET_NWORDS];
}sigset_t;

// 单个信号信息
struct siginfo_t {
   int si_signo;             // 信号编号
   int si_errno;             // 错误码
   int si_code;              // 信号code
   int si_trapno;            // Trap number用于硬件生成信号

   pid_t    si_pid;             // 发送信号的进程PID
   uid_t    si_uid;             // 发送信号的进程的实际用户UID
   int      si_status;          // 退出的值或信号
   clock_t  si_utime;           // 用户消耗时间
   clock_t  si_stime;           // 系统消耗时间
   sigval_t si_value;           // 信号值====================
  
   int      si_int;             // Posix.1b信号的数据（旧版本）
   int*     si_ptr;             // Posix.1b信号（旧版本）
   int      si_overrun;         // 定时器超限计数
   int      si_timerid;         // 定时器ID
   void*    si_addr;            // 内存地址===================
   long     si_band;            // Band Event

   int      si_fd;              // 文件描述符
   short    si_addr_lsb;        // 低位权重地址
};

struct sigaction {
   void (*sa_handler)(int);
   void (*sa_sigaction)(int, siginfo_t*, void*);
   sigset_t sa_mask;                                     // 信号集掩码 为了屏蔽某些信号
   int sa_flags;
   void (*sa_restorer)(void);
};

sa_handler ： 信号处理函数地址（SIG_IGN、SIG_DFL、自定义处理函数）与signal函数的handler参数相同

sa_sigaction: 信号处理函数（上面的信号处理函数扩展）；若简单无参的信号处理函数直接采用sa_handler即可，复杂点则采用sa_sigaction（sa_handler和sa_sigaction互斥）

             【参数1】 信号编号 【参数2】 指向siginfo_t结构体指针  【参数3】 void类型指针 信号传递的数据 若无则NULL

sa_mask:      在执行信号处理函数期间，阻塞哪些信号；【信号处理函数执行期间屏蔽哪些信号】

sa_flags:     标志位 
              SA_NOCLDWAIT:  如果signo为SIGCHILD，则子进程终止时不会转变为僵死（zombie）进程
      
              SA_NOCLDSTOP:  当子进程stop或restore时不会生成SIGCHLD信号 (no child stop)

              SA_NODEFER:    不阻塞从某个信号自身的信号处理函数中接受此信号(允许信号处理函数再次发送该信号，允许自身循环嵌套)

              SA_RESTART:    系统调用在接收到信号，处理完信号处理函数后系统会被自动重启

              SA_SIGINFO:    使用sa_sigaction字段中指定的信号处理函数，不能用sa_handler作为信号处理函数

sa_restorer: 指向一个恢复函数的指针，用于恢复某些机器状态; 通常设置NULL
===============================================================================
进程在执行sa_handler 或 sa_sigaction所定义的信号处理函数之前，首先将sa_mask这组信号先添加到进程的PCB块中指定的信号掩码字段中，

当进程执行完信号处理函数之后再恢复原本的信号掩码，将sa_mask这组信号集从信号掩码字段中删除。

想象场景：在执行信号处理函数期间，又有一个信号到达进程，那么怎么做？ 如果去处理新进来信号的处理函数就会陷入无限嵌套

解决方案： 信号掩码 如果在执行信号处理函数期间，接受到新的信号，属于信号掩码中的信号的话，信号掩码中的信号将会被阻塞暂时得不到处理，直到这些信号从进程的信号掩码中移除 【换言之 若在执行某个信号处理函数期间，（属于信号掩码中的信号）信号再次进入，则会被阻塞，直至信号被从信号掩码中移除，新信号的处理函数才会被执行】，避免了信号之间的竟态；
```
# 三、进程对信号的处理、处理的机制
```
进程对信号的处理有三种方式： （1） SIG_DFL 系统默认对信号处理  （2）SIG_IGN 忽略信号  （3）自定义信号处理函数

// 对signal函数的改写
typedef void(*sig_t)(int);
sig_t signal(int signo, sig_t handler);

#define SIG_DFL((sig_t)0) 
#define SIG_IGN((sig_t)1)
#define SIG_ERR((sig_t)-1)                                   // signal函数调用出错返回
```

# 四、信号集的API
## 4.1 信号集的API
```
// （1）初始化信号集，集合中【不包含任何信号】
int sigemptyset(sigset_t* set);

// （2）初始化信号集，集合中【包含所有的信号】
int sigfillset(sigset_t* set);

//  (3) 向信号集中add一个信号
int sigaddset(sigset* set, int signo);

//  (4) 从信号集中del一个信号
int sigdelset(sigset* set, int signo);

//  (5) 判断当前signo是否在信号集中
int sigismember(const sigset_t* set, int signo);
```
## 4.2 获取信号描述信息
```
在Linux中，信号-------信号描述信息（字符串）

(1) 获取信号描述信息方式一： sys_siglist[信号名称] 或 sys_siglist[信号编号]   类型 char*

(2) 获取信号描述信息方式二： char* strsignal(int signo); 

(3) 获取信号描述信息方式三： void psignal(int signo, const char* s);   // s表示在输出的时候加一些自己定义的字符串
```
## 4.3 信号集掩码的API
```
--------------------------------------------------------------------------------------------------------------------------
int sigprocmask(int how, const sigset_t* set, sigset_t* oldset);

how: (1) SIG_BLOCK     将参数set的所有信号加入【add动作】到进程的信号掩码中

     (2) SIG_UNBLOCK   将参数set的所有信号移除【remove动作】从进程的信号掩码中

     (3) SIG_SETMASK   将原进程的参数oldset信号集用新的信号集set替代【reset动作】

set: 将参数set设置的信号集的信号，加入、删除、重置到当前进程的信号掩码中，如果为NULL，表示对当前进程的信号掩码不做修改

oldset: 保存原进程中对于信号集的掩码设置信息，如果为NULL，则不保存原信号集的掩码状态
--------------------------------------------------------------------------------------------------------------------------
int sigsuspend(const sigset* set);

作用：就是类似sigprocmask中how设置为SIG_SETMASK的情形，用set信号集替换当前进程的信号集；

区别：sigsuspend函数重置完新的信号集set之后，会挂起当前进程，直至【捕获到信号不属于set集合】进程才能被唤醒；

      唤醒的过程中执行信号处理函数，当信号处理函数返回，sigsuspend函数会将进程的信号掩码恢复成调用之前的值; 【目的可以一直接收信号】

      如果【捕获到信号属于set集合】是新植入的set信号集中信号，进程不会被唤醒，继续挂起

// 同如下的操作
sigprocmask(SIG_SETMASK, &set, &oldset);       // 重置当前进程的信号集掩码 并保存原信号集掩码
pause();                                       // 进程挂起
sigprocmask(SIG_SETMASK, &oldset, NULL);       // 恢复原进程的信号集掩码
--------------------------------------------------------------------------------------------------------------------------
int sigpending(sigset_t* set);

作用： 获取当前进程处于等待状态的信号集，set为出参
```
## 4.4 小的范例程序
```
// 让进程处于阻塞状态直至某个信号到来，进程解除阻塞继续往下执行
sigset_t set;
int signo;

sigemptyset(&set);
sigaddset(&set, SIGINT);
if (sigwait(&set, &signo) == -1) {            // 只有当SIGINT信号到达进程 才会执行下面的printf语句
    perror("sigwait");
    return -1;
}
printf("Receive signo = %d\n", signo);

// 信号编程注意事项
（1）不能调用不可重入函数：信号处理的异步性，无法确保进程状态，若调用了不可重入函数，可能会导致死锁；（例如不可重入函数printf）

 (2) 信号处理函数访问共享数据必须加锁

 (3) 信号处理函数不能进行malloc、new操作，可能会导致内存泄漏

 (4) 信号处理函数尽量不要使用IO操作，因为IO操作都是阻塞的，可能会导致信号排队问题； 【可以采用异步IO、非阻塞的系统调用时OK的】

 (5) 信号处理函数的实现code逻辑跳转： siglongjump函数

// 信号的屏蔽机制
信号屏蔽作用：保护进程受到不必要的信号干扰和损失（信号和进程 信号和信号 会形成竟态）

信号屏蔽概念： 哪些信号可以被接受处理？ 哪些信号应该被阻塞挂起？    kernel来检测信号处于挂起还是能被执行

信号屏蔽： 将该信号加入挂起队列中，等待信号被解除屏蔽，再触发信号处理函数

// 信号的排队机制
信号会进入 信号队列，解除阻塞才会被触发； 解除阻塞的顺序：信号的编号值越小，会先被解除阻塞

信号队列： 内核维护信号队列， 进程收到一个信号的时候，内核会将信号加入信号队列中，创建一个siginfo_t的结构保存该信号的信息，执行完该信号的处理函数后，内核将该信号从信号队列中删除，并将信号对应的siginfo_t结构体传给信号处理函数

ulimt -a  查看信号队列的size
```