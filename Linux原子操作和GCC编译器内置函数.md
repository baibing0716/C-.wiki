# 一、 Linux原子操作

## 1.1 概述
```
原子操作的概念：原子操作就是指指令原子执行，线程执行期间无法【中断】，是不可分割的操作（不会由于OS的线程调度机制而进行线程的上下文切换）;

原子操作的起源: 赋值语句 a = 3; （翻译汇编如下）
                    线程A
               ldr r0, =0x3000000         // 变量a的地址r0                                线程B`
               ldr r1, = 3                // 写入的值r1保存                               ldr r0, = 0x3000000
               str r1, [r0]               // 将3写入变量a的地址                           ldr r1, = 55
                                                                                         str r1, [r0]  
                    线程B
               ldr r0, = 0x3000000
               ldr r1, = 55                
               str r1, [r0]

人为的理想情况：执行时是 先执行线程A 后执行线程B，实际情况下有可能是执行线程A的同时，线程B`也执行；   

为什么要有原子操作: 存在并发、对资源的竞争，所以要将3条汇编指令作为一个整体运行，这就需要原子操作

原子操作解决哪些问题：解决了对资源并发、竟态问题
```
## 1.2 原子操作的数据结构
```
Linux的内核提供原子操作分为两类（1）针对Int类型变量的原子操作 （2）针对位运算操作的原子变量, 由于直接在内存上操作，故没有对应的数据结构
// 32位
typedef struct {
    int counter;
}atomic_t;

#ifdef CONFIG_64BIT
typedef struct {
    long counter;
}atomic_t;
#endif

// 定义原子变量初始化
atomic_t a;
atomic_t a = ATOMIC_INIT(0);   
```
## 1.3 原子操作的API
```
---------------------------------------Int类型API------------------------------------------
如果是64位则所有API格式 atomic64_*

// 调用原子变量并初始化
ATOMIC_INIT(int val); 

// 读取原子变量的值              返回：原子变量的值
int atomic_read(atomic_t* a);

// 给原子变量赋值（写）
void atomic_set(atomic_t* a, int val);

// 原子变量 + num
void atomic_add(int num, atomic_t* a);

// 原子变量 - num
void atomic_sub(int num, atomic_t* a);

// 原子变量++
void atomic_inc(atomic_t* a);

// 原子变量--   
void atomic_dec(atomic_t* a);

// 原子变量 + 1，               返回：最终原子变量的值
int atomic_inc_return(atomic_t* a);

// 原子变量 - 1                 返回：最终原子变量的值
int atomic_dec_return(atomic_t* a);

// 原子变量 - num               返回：0 成功 失败 非0
int atomic_sub_and_test(int num, atomic_t* a);

// 原子变量 + num < 0 成立      返回：0 成功 失败 非0
int atomic_add_negative(int num, atomic_t* a);

// 原子变量 + 1，               返回：0 成功 失败 非0
int atomic_inc_and_test(atomic_t* a);

// 原子变量 - 1                 返回：0 成功 失败 非0
int atomic_dec_and_test(atomic_t* a);
---------------------------------------Int类型API------------------------------------------

---------------------------------------原子位操作API------------------------------------------
原子位操作：没有对应的数据结构，因为原子位操作直接是在内存上进行的

// 将地址ptr的nr位 置为1
void set_bit(int nr, void* ptr);

// 将地址ptr的nr位 置为0
void clear_bit(int nr, void* ptr);

// 将地址ptr的nr位 翻转
void change_bit(int nr, void* ptr);

// 获取地址ptr的nr位的值
int test_bit(int nr, void* ptr);

// 将地址ptr的nr位 置为1, 并且返回nr位原来的值
int test_and_set_bit(int nr, void* ptr);

// 将地址ptr的nr位 置为0，并且返回nr位原来的值
int test_and_clear_bit(int nr, void* ptr);

// 将地址ptr的nr位 翻转， 并且返回nr位原来的值
int test_and_change_bit(int nr, void* ptr);
```