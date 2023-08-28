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

int raise(int signo);               // 向自身进程发送信号编号为signo的信号

int pthread_kill(pthread_t tid, int signo);    //向线程发送信号编号为signo的信号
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
   act:    新的信号处理函数和信号处理选项
   oldact: 旧的信号处理函数和信号处理选项
   成功： 0   失败： -1
*/
int sigaction(int signo, const struct sigaction* act, struct sigaction* oldact);

/*
    作用：发送信号的系统调用，主要针对实时信号，可以携带参数与sigaction函数配合使用，sa_flags设置为SA_SIGINFO
    pid: 把信号发送给哪个进程
    sig：发送的信号编号
    val：发送信号时携带的数据
*/
int sigqueue(pid_t pid, int sig, const union sigval val);

// 阻塞（处于等待的一个或多个）信号，另一个信号到达是唤醒
int sigwait(const sigset_t* set, int* sig);

// 阻塞进程直至收到一个信号为止
int pause(void);       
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

sa_handler ： 信号处理函数地址（SIG_IGN、SIG_DFL、自定义处理函数）

sa_sigaction: 信号处理函数 【参数1】 信号编号 【参数2】 指向siginfo_t结构体指针  【参数3】 void类型指针 信号传递的数据 若无则NULL

sa_mask:      在执行信号处理函数期间，阻塞哪些信号；【信号处理函数执行期间屏蔽哪些信号】

sa_flags:     标志位 
      
              SA_NOCLDSTOP:  当子进程stop或restore时不会生成SIGCHLD信号 (no child stop)

              SA_RESTART:    系统调用在接收到信号后被自动重启

              SA_SIGINFO:    使用sa_sigaction字段中指定的信号处理器

sa_restorer: 指向一个恢复函数的指针，用于恢复某些机器状态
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