# 一 信号量概述
## 1.1 信号量的同步和锁、原子操作的同步共同点和区别
```
Linux的多进程多线程的同步方式

（1）信号量 

（2）锁（互斥锁、读写锁、自旋锁、文件锁[记录上锁]）、条件变量（优化等待）、

（3）原子操作 CAS

区别：

    锁(mutex)、原子操作(atomic)（1）在访问临界区的时候只能有一个线程或进程访问该临界区  （2）所有锁、条件变量的获取和释放必须是同一线程

    信号量： （1）允许一个以上的线程、进程访问共享资源，主要用来协调多个进程、线程对共享资源的访问  （2）信号量的获取和释放可以不是不同线程

共同点：
   
    都是保护临界资源
```
## 1.2 信号量的分类
```
(1) 内核态信号量

(2) 用户态信号量：划分为 Posix信号量 和 System V 信号量

    Posix信号量：划分为 有名信号量 和 基于内存无名信号量

程序员关注用户态信号量OP即可，内核开发者关注内核信号量的使用

Posix信号量：    （a）信号量值 >= 0 常用于线程间同步  （b）头文件 #include<semaphore.h>

Systema V信号量：（a）信号量是一个集合对应一个结构，信号量只是结构中的一个字段 (b) 头文件 #include <sys/sem.h>
```
# 二、Posix信号量
##  2.1.1 Posix无名信号量多线程之间的使用
```
无名信号量必须是多进程（线程）共享变量，即无名信号量 和 无名信号保护的共享变量 都是多进程（线程）的共享变量

int sem_init(sem_t* sem, int pshared, unsigned int value);
 
  pshared == 0, 同一进程多个线程之间的同步

  pshared > 0,  多个进程之间的同步

int sem_getvalue(sem_t* sem, int* val);  // val为出参，信号量当前值保存在val中

int sem_wait(sem_t* sem);  // 阻塞函数 

int sem_trywait(sem_t* sem); // 非阻塞函数

int sem_post(sem_t* sem);

int sem_destroy(sem_t* sem);
```
```
sem_wait(B) B - 1		sem_wait(A)  A -1		sem_wait(A) A-1		sem_wait(B) B - 1 		sem_wait(A) A - 1
sem_post(A) A +1		sem_post(B)  B +1		sem_post(A) A+1		sem_post(A) A + 1		sem_post(B) B +1

sem_wait(A) A - 1		sem_wait(B)  B - 1 		sem_wait(B) B -1	sem_wait(B) B - 1		sem_wait(A) A - 1
sem_post(B) B + 1		sem_post(A)  A + 1		sem_post(B) B +1	sem_post(A) A + 1		sem_post(B) B + 1
	(1)			      (2)			     (3)			(4) 			       (5)

(1) (2) 的情形设置val可保证多线程的执行顺序 针对两个线程 两个匿名信号量
想（1）上半部分先执行 则设置B sem val = 1 Asem val = 0  想下半部分先执行 B semVal = 0 A semVal = 1
int sem_getvalue(sem_t* sem, int pshared, unsigned int val);

（3） 如果 B semVal = 0 A semVal = 0 会陷入阻塞都执行不了 
         如果 B semVal = 1 A semVal = 1 两个线程都不会阻塞 但无法保证其执行顺序
         若其中有一个为0 一个为1 必有一个线程执行陷入阻塞	

（4）只有当 B semVal = 2 两个线程才不会被阻塞 其余情况都会阻塞


（4）只有当 A semVal = 2 两个线程才不会被阻塞 其余情况都会阻塞

示例如下： 线程2 先执行 线程1 后执行 可以保证多个线程的执行顺序
如下的示例 如改为一个信号量的话，无法保证两个线程执行的先后顺序，因为信号量资源不确定是哪个线程先得到，是随机的。
#include<stdio.h>
#include<sys/unistd.h>
#include<semaphore.h>
#include<sys/types.h>
#include<pthread.h>
int num = 0;
sem_t mysem1, mysem2;    // 定义了两个匿名信号量
void* thread_func1(void* args)
{
    sem_wait(&mysem1);       // -1
    int val = 33;
    int ret1 = sem_getvalue(&mysem1, &val);
    int ret2 = sem_getvalue(&mysem2, &val);
    printf("thread 1111 have the semphore the val of semphore is %d ret1 = %d ret2 = %d\n", val, ret1, ret2);
    num++;
    printf("thread 1111 num = %d\n", num);
    sem_post(&mysem2);      // +1
}
void* thread_func2(void* args)
{
    sem_wait(&mysem2); // -1
    int val = 22;
    int ret1 = sem_getvalue(&mysem1, &val);
    int ret2 = sem_getvalue(&mysem2, &val);
    printf("thread 2222 have the semphore the val of semphore is %d ret1 = %d ret2 = %d\n", val, ret1, ret2);
    num++;
    printf("thread 2222 num = %d\n", num);
    sem_post(&mysem1); // +1

}
int main()
{
    pthread_t tid1, tid2;
    sem_init(&mysem1, 0, 0);
    sem_init(&mysem2, 0, 1);
    pthread_create(&tid1, NULL, thread_func1, NULL);
    pthread_create(&tid2, NULL, thread_func2, NULL);
    pthread_join(tid1, NULL);
    pthread_join(tid2, NULL);
    printf("main end.\n");
    return 0;
}
```
## 2.1.2 无名信号量在共享内存同步时的使用
```
#include<stdio.h>
#include<stdlib.h>
#include<errno.h>
#include<semaphore.h>
#include<sys/unistd.h>
#include<sys/types.h>
#include<sys/stat.h>
#include<sys/mman.h>
#include<fcntl.h>
#define nloop 100
int main(int argc, char** argv)
{
    sem_t sem;
    int num = 0;
    //int fd = open("./log.txt", O_RDWR | O_CREAT, 0644);  // 普通文件作为映射区
    int fd = open("/dev/zero", O_RDWR, 0644);              // 匿名文件作为映射区
    if (fd < 0) {
        printf("open file failed fd = %d\n", fd);
        return -1;
    }
    write(fd, &num, sizeof(int));
    // close(fd) 必须要放在其建立映射关系后 若在mmap之前会有段错误 XXXXX
    void* ptr = mmap(NULL, sizeof(int),  PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
    close(fd);
    if (0 != sem_init(&sem, 1, 1)) {
        printf("semphore init failed.\n");
        return -1;
    }
    int* cnt = (int *)ptr;
    if (fork() == 0) {
        for (int i = 0; i < nloop; ++i) {
            sem_wait(&sem);
            (*cnt)++;
            printf("child process cnt %d\n", *cnt);
            sem_post(&sem);
        }
        return 0;
    } else if (fork() > 0) {
        for (int i = 0; i < nloop; ++i) {
            sem_wait(&sem);
            (*cnt)++;
            printf("parent process cnt %d\n", *cnt);
            sem_post(&sem);
        }
        return 0;
    } else {
        printf("fork error!\n");
        return -1;
    }

}

```
##  2.2 Posix有名信号量

# 三、SystemV信号量
## 3.1 由内核维护信号量集合（生命周期：随着内核）
```
    struct ipc_perm {
        key_t            key;                  // key 通过ftok生成 或者直接设定为int 给SystemV 消息队列 共享内存的函数提供
        uid_t            uid;                  // User ID
        gid_t            gid;                  // Group ID
        uid_t            cuid;                 // 创建者 User ID
        gid_t            cgid;                 // 创建者 Group ID
        unsigned short   mode;                 // 权限标志
        unsigned short   seq;                  // 内核维护的序列号
    };
    struct sem {
        ushort           semval;               // 信号量的值
        short            sempid;               // 最后一次返回该信号量的进程ID号
        ushort           semncnt;              // 等待semval大于当前值的进程个数
        ushort           senzcnt;              // 等待semval = 0的进程数
    };
    struct semid_ds {
        struct ipc_perm  sem_perm;              // 信号量集的操作权限
        struct sem*      sem_base;              // 信号量集数组的首地址
        unsigned short   sem_nsems;             // 数组的个数
        time_t           sem_otime;             // 最后一次的修改时间
        time_t           sem_ctime;             // 成功的创建时间
    };
    
    struct sembuf {
        short            sem_num;               // 除非是一组信号量 否则 sem_num = 0
        short            sem_op;                // 信号量在一次操作中需要改变的数据 两个数 -1（sem_wait操作） +1 (sem_post操作)
        short            sem_flg;               // 通常为SEM_UNDO OS的跟踪信号，当进程在终止时未释放信号量 OS自己释放
    };
```
## 3.2 信号量集的接口
```
头文件：
    #include <sys/sem.h>
/*
作用：创建或获取一个信号量组 

参数：
   key      ftok的返回值 也可以设定为一个unsigned int值
   nsems    表示信号集中信号量个数
   semflg   与创建文件权限位一致

返回值：
   成功：返回信号量集semID  失败：返回-1
*/
int semget(key_t key, int nsems, int semflg);

/*
作用： 对信号量集中的信号量进行PV操作， 从而改变信号量集中信号量的值

参数：
       semID: semget的返回值
       semArr: 信号量集数组
       count： 数组的个数

返回值：
       成功：返回0  失败：返回-1
*/
int semop(int semID, struct sembuf* semArray, size_t count);

/*
作用： 对信号量集中单个信号量的操作

参数：
      semID: semget的返回值
      index: 信号量集中某个信号量的下标索引
      cmd:   操作命令
      ...：  semun联合中的一种
返回值：
       成功：返回0  失败：返回-1
*/
int semctl(int semID, int index, int cmd, ...);

nsems: 表示的创建信号量数组时，创建信号量的个数
index: 表示信号量数组中的index
cmd： 
      IPC_STAT                           // 读取信号量集的数据结构 struct semid_ds 存储在semun联合类型中buf参数 
      IPC_SET                            // 设置信号量集的数据结构 struct semid_ds 传递在semun联合类型中buf参数
      IPC_RMID                           // 删除整个信号量数组从内存中
      SETALL                             // 设置所有信号量的值
      SETVAL                             // 设置某个信号量的值
      GETALL                             // 返回所有信号的值
      GETVAL                             // 返回某个信号量的值
      GETNCNT                            // 返回正在等待资源的进程数目
      GETZCNT                            // 返回正在等待完全空闲的资源的进程数码
      GETPID                             // 返回最后一个执行sem_op操作(PV)的进程的PID

省略的第四个参数：
      union semun {
          int                val;        // 单个信号量的set get
          unsigned short*    array;      // 多个信号量的set get
          struct semid_ds*   buf;        // GET 、SET 信号量集属性
          struct seminfo*    __buf;      // IPC信息缓冲区信息
      };
```
