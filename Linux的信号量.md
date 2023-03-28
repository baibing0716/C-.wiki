# 一 信号量概述
## 1.1 信号量的同步和锁、原子操作的同步共同点和区别
```
Linux的多进程多线程的同步方式

（1）信号量

（2）锁（互斥锁、读写锁、自旋锁、文件锁[记录上锁]）、条件变量（等待）、

（3）原子操作 CAS

区别：

    锁(mutex)、原子操作(atomic)在访问临界区的时候只能有一个线程或进程访问该临界区

    信号量：允许一个以上的线程、进程访问共享资源，主要用于资源计数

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
##  2.1 Posix无名信号量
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
##  2.2 Posix有名信号量

# 三、SystemV信号量
