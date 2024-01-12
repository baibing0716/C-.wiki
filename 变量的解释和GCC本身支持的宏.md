# 一、变量
> 变量的三元组
>> (1) 标识符

    通常获取标识符  #define VARNAME(var) #var                  // 将变量名传递进入转化成为字符串

>> (2) 类型

    通常通过typeid(变量).name()                                // 获取变量的类型
    cout << "变量a的类型名称 " << typeid(a).name() << endl;

    比如用法 auto a = 10.0;  
    if (typeid(a) == typeid(float)) {                         // 判断变量a的类型是否为float
        return true;
    }

>> (3) 属性
```
属性从三个方面看
（I） 存储类别： auto、static、register、extern 

（II）作用域： 程序可以引用该变量的区域

（III）生命周期：指变量在内存中的存储期限
```
# 二、GCC预定义编译宏的全局标识符---manifest contants显性常量
## 2.1 预定义宏如下
```
OS               宏定义              说明
win32 + win64    _WIN32              所有的Windows系统

Win64            _WIN64              只针对64bit Windows系统

Apple            __APPLE__           针对所有Apple系统

Apple            __MACH__            上面备选的方案Apple系统

Android          __Android__          安卓系统

Unix             __unix__             基于Unix的系统

Linux            __linux__            基于Linux

Posix            __POSIX_VERSION      Windows系统含有cygwin（小天鹅）
```
## 2.2 示例如下
```
// 检查Apple系统是MacOS、IPhone、Apple OS
#if __APPLE__
    #include "TargetConditionals.h"
    #if TARGET_OS_IPHONE && TARGET_IPHONE_SIMULATOR
          printf("iPhone stimulator\n");

    #elif TARGET_OS_IPHOEN
          printf("iPhone\n");
    
    #elif TARGET_OS_MAC
          printf("MacOS\n");

    #else
          printf("Other Apple OS\n");
    #endif

#else
    printf("Not an Apple OS\n");
#endif
    return 0;

//  判断是哪个系统
#if __APPLE__
    // apple specific code
#elif __WIN32
    #ifdef __WIN64
       // WIN64
    #else
       // WIN32
#elif __LINUX__
    // linux
#elif __BSD__
    // BSD
#else
    // 通用
#endif
```
# 三、扩展的宏
## 3.1 宏的功能
```
（1）替换功能： 自动替换宏接口的内容

（2）标记功能： 不同的编译宏产生不同环境下code
```
## 3.2 自定义宏
```
// (1) 对一维数组
#define ARRAY_SIZE(arr)   (sizeof(arr)/sizeof(arr[0]))

#define _IS_SAME_TYPE(T1, T2) __builtin_types_compatible_p(__typeof__(T1), __typeof__(T2))

#define _IS_ARRAY(A) !_IS_SAME_TYPE((A), &(A)[0])


```