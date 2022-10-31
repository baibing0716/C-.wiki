# Linux动态库的加载系列函数
### 1. 头文件 
```
#include <dlfcn.h>
```
### 2. 函数族
（1）dlopen：该函数将打开一个新库，并把它装入内存。该函数主要用来加载库中的符号，这些符号在编译的时候是不知道的。<br/>
             这种机制使得在系统中添加或者删除一个模块时，都不需要重新进行编译。<br/>
（2）dlsym：在打开的动态库中查找符号的值。<br/>
（3）dlclose：关闭动态库。<br/>
（4）dlerror：返回一个描述最后一次调用dlopen、dlsym，或dlclose的错误信息的字符串。<br/>

### 3. dlopen函数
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
### 4. dlsym函数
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
### 5.dlclose函数
```
int dlclose (void *handle); 
函数描述： 
　　dlclose用于关闭指定句柄的动态链接库，只有当此动态链接库的使用计数为0时,才会真正被系统卸载。
```

### 6. dlerror函数
```
函数原型: 
　　const char *dlerror(void); 
　　函数描述： 
　　成功：返回NULL  失败: 返回出错信息，
```