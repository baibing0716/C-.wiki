# 一、 Linux原子操作-----通常针对单个变量、位操作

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

原子操作的实现： 
                   旧系统 以往的8086是通过lock锁总线的方式，避免所有的内存访问（锁总线）

                   新系统 lock指令只是阻止其它CPU访问相关的内存空间（锁内存空间方式）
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
# 二、GCC的内置原子操作函数
## 2.1 原子操作和互斥锁
```
互斥锁：针对的是多线程临界资源，实现互斥；性能较原子操作而言，较低

原子操作：一般来说并发环境下针对的是单个变量，性能较高，适用范围窄
```
## 2.2 GCC内置原子操作的API
```
__sync_*系列的built-in函数族

// 返回值：原来更新前的值
type __sync_fetch_and_add(type* ptr, type val, ...);

type __sync_fetch_and_sub(type* ptr, type val, ...);

type __sync_fetch_and_or(type* ptr, type val, ...);

type __sync_fetch_and_xor(type* ptr, type val, ...);

type __sync_fetch_and_and(type* ptr, type val, ...);

type __sync_fetch_and_nand(type* ptr, type val, ...);

// 返回值：更新后的值
type __sync_add_and_fetch(type* ptr, type val, ...);         // +

type __sync_sub_and_fetch(type* ptr, type val, ...);         // -

type __sync_or_and_fetch(type* ptr, type val, ...);          // or

type __sync_xor_and_fetch(type* ptr, type val, ...);         // xor

type __sync_and_and_fetch(type* ptr, type val, ...);         // and

type __sync_nand_and_fetch(type* ptr, type val, ...);        // not and

解释：可扩展参数 ... 用来表示哪些变量需要memory barrier

      memory barrier: 内存屏障，是同步指令；  由于现代计算机为提高性能而采取"乱序执行"，所以需要memory barrier

      memory barrier作用：同步内存中写操作结果；因此内存屏障一般放在写操作之后，读操作之前

      memory barrier类型： （1）acquire barrier 不允许将barrier之【后】的memory读取指令 move到barrier之【前】(类似Linux kernel中wmb())

                           （2）release barrier 不允许将barrier之【前】的memory读取指令 move到barrier之【后】(类似Linux kernel中rmb()) 

                            (3) full barrier    不论是前移到后，还是后移到前都不允许（类似Linux kernel中mb()）

      memory barrier语法： __sync_synchronize();                  // 在执行读某块内存之前，执行此语句，进行了内存屏障的同步
```

## 2.3 GCC原子操作API之CAS
```
// 如果 oldval == newval, *ptr的值被写入 则返回 true
bool __sync_bool_compare_and_swap(type* ptr, type oldval, type newval, ...); 

// 返回值 操作之前的值
type __sync_val_compare_and_swap(type* ptr, type oldval, type newval, ...);                  
```

## 2.4 GCC原子操作对整型数设置val或置0
```
// 将*ptr = val 返回值： *ptr之前的值
type __sync_lock_test_and_set(type *ptr, type val, ...);

// 将*ptr = 0
void __sync_lock_release(type* ptr, ...);
```
# 三、C++的原子操作
```
std::atomic<T>

bool is_lock_free(): 是否支持无锁操作；                  // atomic_flag true/false

void store(T desired, std::memory_order order);         // set val

T load(std::memory_order order);                        // get

exchange(std::atomic<T>* obj, T desired);               // 访问或修改包含的值，将包含的值替换并返回它前面的值，如果替换成功则返回原来的值

bool compare_exchange_weak(T& expected, T val, memory_order success, memory_order failure);   // 比较交换 性能较好 通常用法需要 while循环 直至该函数返回true

bool compare_exchange_strong(T& expected, T val, memory_order success, memory_order failure);

其它函数
fetch_add、fetch_sub等
```