# 一、Linux动态库的API
## 1.1 头文件 
```
#include <dlfcn.h>
```
## 1.2 函数族
（1）dlopen：该函数将打开一个新库，并把它装入内存。该函数主要用来加载库中的符号，这些符号在编译的时候是不知道的。<br/>
             这种机制使得在系统中添加或者删除一个模块时，都不需要重新进行编译。<br/>
（2）dlsym：在打开的动态库中查找符号的值。<br/>
（3）dlclose：关闭动态库。<br/>
（4）dlerror：返回一个描述最后一次调用dlopen、dlsym，或dlclose的错误信息的字符串。<br/>

## 1.3 dlopen函数
```
格式：

void *dlopen(const char* filename, int flag);

作用：

打开动态链接库，返回一个动态链接库的句柄给调用进程

参数：

1. 要打开的动态库链接的文件名（可包含路径） *.so

2. flag

详解flag 分为三个方面

（1）如何解析

RTLD_LAZY: 在dlopen返回前，对于动态库中的“未定义的符号”不执行解析（只对函数引用有效，对于变量引用总是立即解析）

RTLD_NOW:  需要在dlopen返回前，“解析出所有未定义符号，如果解析不出来”，在dlopen会返回NULL，错误为：: undefined symbol: xxxx.......

（2）作用范围

RTLD_LOCAL:  与RTLD_GLOBAL作用相反，动态库中定义的符号不能被其后打开的其它库重定位

RTLD_GLOBAL: 动态库中“定义的符号可被其后打开的其它库重定位”

（3）作用方式

RTLD_NODELETE:  在dlclose()期间不卸载库，并且在以后使用dlopen()重新加载库时不初始化库中的静态变量

RTLD_NOLOAD:    不加载库。可用于测试库是否已加载(dlopen()返回NULL说明未加载，否则说明已加载），也可用于改变已加载库的flag

RTLD_DEEPBIND:  在搜索全局符号前先搜索库内的符号，避免同名符号的冲突


常用组合 ： int flag = RTLD_NOW | RTLD_LOCAL;

```
## 1.4 dlsym函数
```
函数原型： void* dlsym(void* handle,const char* symbol);

参数1：为dlopen的返回值 参数2:symbol就是要求获取的函数的名称

函数返回值是void*, 指向函数的地址，供调用使用

解释：dlsym根据动态链接库操作句柄(pHandle)与符号(symbol),返回【符号】对应的地址。

     通俗讲 根据pHandle与symbol（常量字符串---即函数名称），返回其symbol（函数名称）对应的调用地址

假设动态库中包含void mytest()函数

在使用so时前声明一个函数指针void (*pMytest)(),然后使用dlsym函数将函数指针pMytest指向mytest函数，如下

pMytest = (void (*)())dlsym(pHandle, "mytest");

pMytest则指向的是mytest函数地址.

dlsym的特殊点：

（1） 其中symbol参数是一个以null结尾的符号名。

返回值是这个符号加载到内存中的地址。如果这个符号 在指定的目标 或者 在由dlopen(3)装载指定的目标时自动装载的其他共享目标中都没有找到，dlsym()返回NULL指针。、

(dlsym在这些动态目标中执行广度优先搜索)。

（2）由（1）引入的问题  由于符号的值本身可能实际就是NULL，因此，返回的NULL不能直接用来判断是否出错！所以，必须通过dlerror(3)函数以清理掉之前的错误状态，然后调用

dlsym()，最后调用dlerror(3)，然后将其返回值保存到一个变量，最后检查是否这个保存的变量值不为NULL

（3）第一个参数pHandle的特殊值：

RTLD_DEFAULT

使用默认的共享目标搜索顺序来找到要找的符号第一次出现的地方。这个搜索范围包含可执行文件中的全局符号以及这个可执行文件的依赖项

（也就是使用RTLD_GLOBAL标志动态加载的共享目标）

RTLD_NEXT

在当前搜索顺序中找，在当前的目标之后，要找的符号下一次出现的地方。 这就允许向在另一个共享目标中的函数提供一层封装。这样一来，在一个预先加载的共享目标中定义的函数中，就

可以找到并调用在另一个共享目标中的真函数（其实就是一种劫持呢！！！！）。或者有多层的预加载的时候的下一层！
```
## 1.5 dlclose函数
```
int dlclose (void *handle); 
函数描述： 
　　dlclose用于关闭指定句柄的动态链接库，只有当此动态链接库的使用计数为0时,才会真正被系统卸载。
```

## 1.6 dlerror函数
```
函数原型: 
　　const char *dlerror(void); 
　　函数描述： 
　　成功：返回NULL  失败: 返回出错信息，
```
# 二、 动态库加载顺序
## 2.1 动态库的搜索路径顺序
```
（1）编译时参数 -rpath = 路径   首先先从rpath指定路径进行搜索动态库       # g++ hello.c -o hello -WL -rpath=/path/mylib/

（2）环境变量LD_LIBRARY_PATH指定的路径搜索                              # export LD_LIBRARY_PATH=/path/mylib/:$LD_LIBRARY_PATH 

                                                                      # 将自定义动态库路径拼接到LD_LIBRARY_PATH字符串的前面（临时的）

（3）动态库路径配置文件搜索 /etc/ld.so.conf文件指定路径搜索              # (1) echo '/path/mylib/' | sudo tee -a /etc/ld.so.conf
                                                                        
                                                                     # (2) sudo ldconfig   先修改配置文件的方式 再重置系统动态库搜索路径

（4）默认库的路径  /lib/ 或 /usr/lib/                                  # 可以将动态库copy到这两个路径下的任意一个
```
## 2.2 检测exe文件所依赖的动态库
```
ldd -r  xxxxxx.so              # 查看so库链接状态和错误信息

ldd xxxxxx.so                  # 查看动态库的依赖关系

nm -g   xxxxxx.so              # 查看so的暴露的符号表

file  xxxxxx.so                # 查看so库的文件信息
     XXXXXXXXXXX, with debug_info, not stripped     表示的是带有符号表的so

     XXXXXXXXXXX, stripped                          表示的是无符号表的so

export LD_LIBRARY_PATH = /home/test/:$LD_LIBRARY_PATH  # 在一个路径前添加一个路径

ldconfig         是将文件/etc/ld.so.conf列出的路径下的库文件缓存到/etc/ld.so.cache以供使用，因此当安装完一些库文件，或者修改/etc/ld.so.conf增加了库的新的搜索路径，需要运行一下ldconfig，使所有的库文件都被缓存到文件/etc/ld.so.cache中，如果没做，可能会找不到刚安装的库。
=========》在配置文件/etc/ld.so.conf添加完新增动态库位置，然后执行ldconfig类似于 重新source了一遍配置文件
```                                                        
## 2.3 调试动态库
```
工具： strace                                                        # strace -f -e open,openat 程序名

参数： -f 表示跟踪子进程

      -e 跟踪的系统调用函数为 open和 openat函数

调试宏： LD_DEBUG、 LD_PRELOAD (这是两个宏)                           # LD_DEBUG=libmytest.so 程序名               显示动态库libmytest.so加载过程

-----------------------------------------------------------------------------------------------------
LD_PRELOAD： 一般用法 自己先实现一个动态库，用自己func替换调用者的func； 比如自定义一个printf函数替换原调用这的printf

my_printf.c文件

#include <stdarg.h>
#include <stdlib.h>

int printf(const char* format, ...)
{
    va_list ap;
    va_start(ap, format);
    int ret = vfprintf(stdout, format, ap);
    va_end(ap);
    return ret;
}

gcc -shared -fPIC my_printf.c -o libmytest.so

export LD_PRELOAD=/path/mylib/libmytest.so
-----------------------------------------------------------------------------------------------------         
```
## 2.4 链接时动态库找不到骚操作
```
(1) 期望路径存在的动态库文件 将实际的动态库文件 copy 到期望的动态库路径下

(2) 创建软链接的方式       ln -s  实际动态库路径 期望的动态库路径      # ln -s /path/actual/location/libmytest.so  /path/expected/location/libmytest.so
```
## 2.5 动态库的常见的写法
```
*******************************************************************************************************************
int flag = RTLD_NOW | RTLD_LOCAL;
void* phandler = dlopen("动态库名称",  flag)
*******************************************************************************************************************
if (phandler == NULL) {
    perror("dlopen error");
    return NULL;
}
*******************************************************************************************************************
函数指针类型的变量 = dlsym(phandler, "函数名称");                         # 常用于动态库的重写、动态库的函数调用

函数指针类型的变量 = dlsym(RTLD_NEXT, "函数名称");                        # 常用于hook 对系统调用可以进行重新封装
*******************************************************************************************************************
```
# 三、动态库出错总结
```
(1) ldd -r  动态库的全路径                 # 不能出现 undefined symbol标志

解决方案： 出现undefined symbol标志情况

   （a） 若是标准库的符号  ls /usr/lib/x86_64-linux-gnu/ | grep 标准库名， 将标准库 -l链接

         若是链接进去 报错 /usr/bin/ld: cannot find -lxxxx

         原因： （I）系统没有安装对应lib （II）系统安装的lib版本不匹配  （III）lib(.so)的symbol link不正确，未链接到正确的标准库文件

        针对（III）的解决方案： （1）cd /usr/lib/x86_64-linux-gnu/  (2) 执行 sudo ln -s libcups.so.2 libcups.so 

                               (3) 再通过 ldd -r  动态库的全路径 查看符号表的依赖是否完备

   （b）自定义库的符号

        （I）检查方式1 编译选项添加   -Xlinker --unresolved-symbols=ignore-in-shared-libs

        （II）检查方式2 nm -g libxxx.so 若输出较多的话，可以重定向到文件追踪 

     通过如下面cmd：
     c++filt 编译器函数名                 # 查看符号对应的实际函数  在符号表中查找对应的函数符号
```