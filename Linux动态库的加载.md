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

### 3. 函数dlopen
```
格式：

void *dlopen(const char* filename, int flag);

作用：

打开动态链接库，返回一个动态链接库的句柄给调用进程

参数：

1. 动态库链接的文件名 *.so
2. flag

详解flag 分为三个方面

（1）如何解析

RTLD_LAZY: 在dlopen返回前，对于动态库中的**未定义的符号**不执行解析（只对函数引用有效，对于变量引用总是立即解析）

RTLD_NOW:  需要在dlopen返回前，**解析出所有未定义符号，如果解析不出来**，在dlopen会返回NULL，错误为：: undefined symbol: xxxx.......

（2）作用范围

RTLD_LOCAL:  与RTLD_GLOBAL作用相反，动态库中定义的符号不能被其后打开的其它库重定位

RTLD_GLOBAL: 动态库中**定义的符号可被其后打开的其它库重定位**

（3）作用方式

RTLD_NODELETE:  在dlclose()期间不卸载库，并且在以后使用dlopen()重新加载库时不初始化库中的静态变量

RTLD_NOLOAD:    不加载库。可用于测试库是否已加载(dlopen()返回NULL说明未加载，否则说明已加载），也可用于改变已加载库的flag

RTLD_DEEPBIND:  在搜索全局符号前先搜索库内的符号，避免同名符号的冲突


常用组合 ： int flag = RTLD_NOW | RTLD_LOCAL;

```
