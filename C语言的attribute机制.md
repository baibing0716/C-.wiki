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
norturn

noinline

always_inline

pure

const

constructor                 main函数之前执行构造函数    

destructor                  main函数之后执行析构函数

sentinel

format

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
static void __attribute__((constructor)) __reg_moudle(void) 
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
aligned         

packed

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