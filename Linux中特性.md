# 一. Linux中结构体的宏的特性
## 1. 获得结构体(TYPE类型)的变量成员(MEMBER)在此结构体中的偏移量
```
#define offsetof(TYPE, MEMBER) ((size_t) &((TYPE *)0)->MEMBER)

解释如下：
（1）( (TYPE *)0 )                      将0转型为TYPE类型指针，即TYPE类型的指针的地址是0。
（2）((TYPE *)0)->MEMBER                访问结构中的数据成员。
（3）&( ( (TYPE *)0 )->MEMBER )         取出数据成员的地址。由于TYPE的地址是0，这里获取到的地址就是相对MEMBER在TYPE中的偏移。
（4）(size_t)(&(((TYPE*)0)->MEMBER))    结果转换类型。对于32位系统而言，size_t是unsigned int类型；对于64位系统而言，size_t是unsigned long类型。
```
## 2. 通过【member addr】找到结构体地址【structure addr】
```
#define container_of(PTR, TYPE, MEMBER) ({			\
	__typeof__(((TYPE *)0)->MEMBER) *__FIELD_PTR = (PTR);	\
	(TYPE *)((char *) __FIELD_PTR - offsetof(TYPE, MEMBER));	\
})

解释： __typeof__()函数内核对C语言的扩展，为了获取()内的数据类型，类比C++ typeid的功能

      PTR是MEMBER对应的地址
```
## 3. Linux系统的限制
```
（1）编译时的限制 如int规定的INT_MAX, INT_MIN，编译时的限制一般以【头文件】的形式存在

（2）运行时的限制 分为（a）与文件目录有关的  （b）与系统相关的

（a）与文件目录有关的
/* 所有函数返回值：若成功，返回相应值；若出错，返回 -1 */
long pathconf(const char *pathname, int name);   // 用路径名作为参数  

long fpathconf(int fd, int name);                // 用文件描述符作为参数  

（b）与系统相关
long sysconf(int name);

```