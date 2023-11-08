# 1. 各种锁的作用对象
```
临界区： 信号量、 互斥锁、 读写锁、 抢占（semaphore mutex  rw-lock  preempt）

CPU:    原子变量、自旋锁（atomic、 spinlock）

内存：   RCU机制、内存屏障（read copy update   memory barrier）

Cache:  Per-Cpu
```
# 2. 针对CPU的锁
```
(1)  atomic<int> x;    或  atomic_int_t x;              // load（读）, store（写），compare_and_swap方法


(2)  spinlock_t spinlock;-----------锁定时间短

     spin_lock(&spinlock);

     // 临界资源

     spin_unlock(&spinlock);
```
# 3. 针对临界资源
```
(1) semaphore本质是一个计数器，描述临界资源数目的计数器
struct semaphore {
    spinlock_t spinlock;
    unsigned int count;
    struct list_head wait_list;
};

    sem_wait();          // - 1

    sem_post();          // + 1

(2) mutex

(3) pthread_rdlock (读高频 写低频)

    pthread_wrlock

(4) 抢占：涉及进程上下文切换

    中断：中断上下文切换
```