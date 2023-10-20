# 一、attribute语法的起源
## 1.1 attribute的属性概述
```
GNU C的编译器优化的机制，作用如下：（1）设置函数属性    （2）设置变量属性  （3）设置类型属性

当__attribute__修饰一个函数时，就是函数的说明符号，跟inline, Noreturn属于同一类

当__attribute__修饰一个对象时，就是类似结构体类型限定符，和const, volatile, restrict雷同

当__attribute__修饰一个结构体、联合体、枚举等类型时，__attribute__必须放在类型标识符之前                        // 即设置类型属性 必须将其放在前面

语法格式： __attribute__((attribute-list))                            # 可以设定多个属性
```
## 1.2 attribute所支持的函数属性
```
norturn                    该属性通知编译器该函数从不返回值（解决问题：调试时不能晕倒返回值就退出来，该属性可以避免出现错误信息

noinline

always_inline

pure

const

constructor                 使得该函数在main函数之前执行构造函数    

destructor                  使得该函数在main函数之后执行析构函数

sentinel

format                      使得修饰的函数加上类似printf、scanf的特征              

format_arg

section

used

unused         

deprecated

weak                       当我们用__attribute__((weak))修饰func()函数后，func就是一个弱符号。
                           不管外部是否定义了func()我们都可以链接通过，当外部定义了就调用外部的func函数，
                           当外部没有定义时就调用本模块的func函数。但实际上本模块并没有定义func函数，所以在调用时我们判断一下函数指针是否为空，以免造成段错误。

malloc

alias

warn_unused_result

nonnull

nothrow                    不抛出C++异常


举例：
static void __attribute__((constructor)) __reg_moudle(void)      // 返回值 + __attribute__((constructor)) + 函数名
{
    printf("__reg_moudle called\n");
}

static void __attribute__((destructor)) __unreg_moudle(void) 
{
    printf("__unreg_moudle called\n");
}

int main()
{
    printf("hello world\n");
    return 0;
}

执行结果：
__reg_moudle called
hello world
__unreg_moudle called
```

## 1.3 类型属性
```
aligned         对齐设定n        类型 + __attribute__(__aligned__(n)) + 变量

packed          1字节对齐        类型 + __attribute__((packed))

bitland

实例：
__attribute__((packed))        取消对齐原则，按照紧密对齐（即1字节对齐）

__attribute__(__align__(n))    n = 1/2/4/8等，可以按2的整数倍对齐，定义最小的对齐边界

--------------------------------情形1-------------------------------------------
typedef struct test {
    int a;
    char c;
}__attribute__(__align__(32))Test;

sizeof(Test) = 32;                      # Test类型的大小为32字节

--------------------------------情形2-------------------------------------------
typedef struct test {
    int a;
    char c;
}__attribute__(__align__(1))Test;

sizeof(Test) = 8;                      # Test类型的大小为8字节 

解释：虽然指定了最小对齐值为1字节对齐，系统默认采用4字节对齐， 1 < 4, 会忽略1字节对齐采用4字节对齐（< 4字节取4字节 > 4字节取设定的值）
--------------------------------情形3-------------------------------------------
typedef struct test {
    int a;
    char c;
}Test __attribute__(__align__(32));

sizeof(Test) = 8;                      # Test类型的大小为8字节

__attribute__(__align__(32))此时修饰的Test变量，只影响对齐，不影响结构的大小，Test的地址是32字节对齐
```

## 1.4 变量属性
```
alias

at(address)

aligned

packed

deprecated

noinline

weak

weakref("target")

section("name")

unused

used

visibility("visibility_type")

zero_init
```
# 二、编译器的内建函数
## 2.1 内建函数介绍和用途
```
内建函数： 编译器内部实现的函数; 通常格式__builtin_

内建函数用途： 
          (1)处理变长参数列表 Args& ...arg

          (2)处理程序异常 exception

          (3) 程序编译优化、性能优化

          (4) 查看函数运行过程中堆栈信息

内建函数分类：
          （1） 编译器内建函数

           (2)  C标准库的内建函数
```
## 2.2 编译器常见的内建函数
```
(1) void* __builtin_return_address(LEVEL)                                            # 常用

LEVEL    0       返回【当前函数】的返回地址

         1       返回【当前函数的调用者】的返回地址

         2       返回【当前函数的调用者的调用者】的返回地址

(2) void* __builtin_frame_address(LEVEL)                                              # 常用

LEVEL    0       查看【当前函数】的栈帧地址

         1       查看【当前函数的调用者】的栈帧地址

         2       查看【当前函数的调用者的调用者】的栈帧地址

void test()
{
    int *p = __builtin_frame_address(0);
    printf("current function test frame: %p\n", p);

    p = __builtin_frame_address(1);
    printf("father function main frame: %p\n", p);
}

int main()
{
    int *p = __builtin_frame_address(0);
    printf("main frame: %p\n", p);
    printf("------------------\n");
    test();
    return 0;
}
输出结果：
main frame: 0x7ffe18caf260
------------------
current function test frame: 0x7ffe18caf240
father function main frame: 0x7ffe18caf260

(3) int __builtin_constant_p(exp, n)

编译时判断n是否为常量， n若为常量，则函数返回1，否则返回0（编译优化）

#define _dma_cache_sync(addr, sz, dir)
do {
     if (__builtin_constant_p(dir)) {
         __inline_dma_cache_sync(addr, sz, dir);
     } else {
         __arc_dma_cache_sync(addr, sz, dir);
     }
}while (0);

(4) T __builtin_expect(exp, c);                                                       # 常用          
  
函数有两个参数，返回值若是exp，就是告诉编译器参数exp的比c的值可能性更大；编译器根据提示信息，做分支预测代码优化

int a = __builtin_expect(3, 10);
printf("a likely %d\n", a);                       # 3

int a = __builtin_expect(3, 100); 
printf("a likely %d\n", a);                       # 3

int a = __builtin_expect(3, 1000);
printf("a likely %d\n", a);                       # 3
---------------------------------------------------------------------
// 通常用法如下：
#pragma once

#if defined(__GNUC__) && __GNUC__ >= 4
#define LIKELY(x) (__builtin_expect((x), 1))
#define UNLIKELY(x) (__builtin_expect((x), 0))
#else
#define LIKELY(x) (x)
#define UNLIKELY(x) (x)
#endif
---------------------------------------------------------------------
```
## 2.3 glibc标准库提供的内建函数（不常用）
```
__builtin_clz(x)               # 计算x【前导】0的个数; x = 0时结果未定义

__builtin_ctz(x)               # 计算x【末尾】0的个数; x = 0时结果未定义

__builtin_ffs(x)               # 返回x中最后一个1的位从后向前的第几位 示例： __builtin_ffs(0x789) = 1;  __builtin_ffs(0x78c) = 3;

__builtin_popcount(x)          # x中1的总个数

__builtin_parity(x)            # x中1的总个数是奇数还是偶数

__builtin_nearbyint(x)         # x经过四舍五入的结果

__builtin_floor(x)             # 向下取整

__builtin_ceil(x)              # 向下取整

__builtin_trunc(x)             # 直接去掉x的小数部分，返回x的整数部分

__builtin_sqrt(x)              # 对x开平方，返回结果
```