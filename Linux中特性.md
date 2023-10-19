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
## 2. 通过【PTR member addr】找到结构体地址【structure addr】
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
# 二、 Linux系统中系统调用(宏改变)
## 2.1 Libc的malloc、free、memset的实现
```
// (1) 通过宏重新改写libc库的提供malloc、free、memset 
-----------------------------------------------
#ifdef CONFIG_NOLIBC
void *__uring_memset(void *s, int c, size_t n);
void *__uring_malloc(size_t len);
void __uring_free(void *p);

#define malloc(LEN)		__uring_malloc(LEN)
#define free(PTR)		__uring_free(PTR)
#define memset(PTR, C, LEN)	__uring_memset(PTR, C, LEN)
#endif
-----------------------------------------------

// (2) 自己实现 __uring_memset、__uring_malloc、__uring_free
void *__uring_memset(void *s, int c, size_t n)
{
	size_t i;
	unsigned char *p = s;
	for (i = 0; i < n; i++) {
		p[i] = (unsigned char) c;
		__asm__ volatile ("");              // 定义的空的内联汇编ASM，避免字段矢量化，如果不这样的化对于liburing库来说太过臃肿        
	}
	return s;
}

struct uring_heap {
	size_t		len;
	char		user_p[] __attribute__((__aligned__));      // 内核对于堆空间的定义 
};

void *__uring_malloc(size_t len)
{
	struct uring_heap *heap;

	heap = __sys_mmap(NULL, sizeof(*heap) + len, PROT_READ | PROT_WRITE,
			  MAP_ANONYMOUS | MAP_PRIVATE, -1, 0);     // 堆空间的地址匿名映射到内核缓存区
	if (IS_ERR(heap))
		return NULL;

	heap->len = sizeof(*heap) + len;
	return heap->user_p;
}

void __uring_free(void *p)
{
	struct uring_heap *heap;

	if (uring_unlikely(!p))
		return;

	heap = container_of(p, struct uring_heap, user_p);    // 释放堆空间的时候，根据堆中字段user_p的地址p计算struct uring_heap起始地址; [字段:字段地址]
	__sys_munmap(heap, heap->len);
}
// (3) __sys_mmap和 __sys_munmap实现
static inline void *__sys_mmap(void *addr, size_t length, int prot, int flags,
			       int fd, off_t offset)
{
     int nr;

#if defined(__NR_mmap2)
	nr = __NR_mmap2;
	offset >>= 12;
#else
	nr = __NR_mmap;
#endif
     return (void *) __do_syscall6(nr, addr, length, prot, flags, fd, offset);
}

static inline int __sys_munmap(void *addr, size_t length)
{
	return (int) __do_syscall2(__NR_munmap, addr, length);
}

// (4) __do_syscall6 和  __do_syscall6的最终实现
#define __do_syscall6(NUM, ARG1, ARG2, ARG3, ARG4, ARG5, ARG6) ({	\
	intptr_t rax;							\
	register __typeof__(ARG4) __r10 __asm__("r10") = (ARG4);	\
	register __typeof__(ARG5) __r8 __asm__("r8") = (ARG5);		\
	register __typeof__(ARG6) __r9 __asm__("r9") = (ARG6);		\
									\
	__asm__ volatile(						\
		"syscall"						\
		: "=a"(rax)	/* %rax */				\
		: "a"((NUM)),	/* %rax */				\
		  "D"((ARG1)),	/* %rdi */				\
		  "S"((ARG2)),	/* %rsi */				\
		  "d"((ARG3)),	/* %rdx */				\
		  "r"(__r10),	/* %r10 */				\
		  "r"(__r8),	/* %r8 */				\
		  "r"(__r9)	/* %r9 */				\
		: "rcx", "r11", "memory"				\
	);								\
	rax;								\
})

#define __do_syscall6(NUM, ARG1, ARG2, ARG3, ARG4, ARG5, ARG6) ({	\
	intptr_t eax  = (intptr_t)(NUM);				\
	intptr_t arg6 = (intptr_t)(ARG6); /* Always in memory */	\
	__asm__ volatile (						\
		"pushl	%[_arg6]\n\t"					\
		"pushl	%%ebp\n\t"					\
		"movl	4(%%esp),%%ebp\n\t"				\
		"int	$0x80\n\t"					\
		"popl	%%ebp\n\t"					\
		"addl	$4,%%esp"					\
		: "+a"(eax)		/* %eax */			\
		: "b"(ARG1),		/* %ebx */			\
		  "c"(ARG2),		/* %ecx */			\
		  "d"(ARG3),		/* %edx */			\
		  "S"(ARG4),		/* %esi */			\
		  "D"(ARG5),		/* %edi */			\
		  [_arg6]"m"(arg6)	/* memory */			\
		: "memory", "cc"					\
	);								\
	eax;								\
})
```
## 2.2 类比Linux提供的系统调用
```
(1) 查看系统调用shell CMD 
 
    man 2 syscall

(2) 查看具体系统调用

    cat /usr/include/sys/syscall.h
 
    cat /usr/include/bits/syscall.h

    cat /usr/include/asm/unistd.h

(3) 所有的系统调用格式如下：
// syscall.h文件中
#ifdef __NR_bind
# define SYS_bind __NR_bind
#endif

......

#ifdef __NR_chmod
# define SYS_chmod __NR_chmod
#endif


// unistd.h文件中定义了不同平台对于每个系统调用的接口的编号
#define __NR_bind 49
......
#define __NR_chmod 90

(4) 编程如何使用？
syscall(SYS_bind, sockfd, addr, addrlen);           # 使用方式 SYS_bind  bind函数本身的参数
syscall(SYS_chmod, pathname, mode);                 # 使用方式 SYS_chmod chmod函数本身的参数

示例： 向线程组tgid中线程ID为tid发送信号
#define _GNU_SOURCE
#include <unistd.h>
#include <sys/syscall.h>
#include <sys/types.h>
#include <signal.h>

int main(int argc, char *argv[])
{
   pid_t tid;

   tid = syscall(SYS_gettid);
   syscall(SYS_tgkill, getpid(), tid, SIGHUP);         # getpid()获取线程组的ID   
}
```