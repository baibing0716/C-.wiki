# 一、涉及的数据结构和接口
## 1.1 数据结构
```
头文件 #include <io.h>

struct _finddata_t
{
   unsigned  attrib;                // 文件属性
   time_t    time_create;           // 创建时间
   time_t    time_access;           // 最后一次访问时间
   time_t    time_write;            // 最后一次修改时间
   _fsize_t  size;                  // 文件的字节数
   char      name[_MAX_FNAME];      // 文件名
};
----------------------------------------------------
文件属性 attrib的表示（位的表达方式） 
_A_ARCH  （存档）
_A_HIDDEN（隐藏）
_A_NORMAL（正常）
_A_RDONLY（只读）
_A_SUBDIR（文件夹）
_A_SYSTEM（系统）
```
## 1.2 API接口
```
(1)  long _findfirst(char* filespec,  struct _finddata_t* fileInfo);

解释： 返回值 成功 返回一个查找的句柄（唯一ID），提供给_findnext函数使用;   失败 返回 -1

       参数  filespec 表名文件的字符串，支持通配符； 如*.c，则表示当前文件夹下所有后缀为C的文件

       作用： 根据当前传递的路径 将当前路径的信息写入fileInfo, 返回当前路径下handler

(2)  int  _findnext(long handler, struct _finddata_t* fileInfo);

解释： 返回值 成功 0 失败  -1
     
       参数 handler 为_findfirst的返回值     

       作用：每找到一个文件就将该文件的信息写入此结构体中

(3)  int  _findclose(long handler);

解释： 返回值 成功 0 失败 -1

      参数 handler 为_findfirst的返回值

      作用：关闭由_findfirst所创建的句柄
```
# 二、 LinuxC使用inotify监控文件或目录变化
## 2.1 inotify前言
```
inotify  监控的对象： 监控文件夹(整个文件夹下的目录、文件【但不包括子文件夹下的文件、文件夹】);  监控文件(创建、删除、读、写等)； 

         监控目录时，该目录下文件触发事件，能够get到该目录下的该文件的filename;  【监控文件时，无法根据event->name获取到该文件的filename】

inotify: 【不支持递归监控文件夹】； inotify 通过传统的文件描述符工作，可使用 select()，poll()，epoll() 以及由信号驱动的 I/O 来监控 inotify 文件描述符

inotify事件触发机制:  inotify_add_watch之后，【应用程序可以调用read()】从inotify_init()返回的fd读取事件，

                     从而判断哪些事件发生并返回，若读取未发生任何事件，则read阻塞，直至有事件产生从而返回
```
## 2.2 inotify事件的数据结构
```
struct inotify_event 
{  
    int      wd;       // 指向发生事件的监控项的文件描述符，该字段值由之前对 inotify_add_watch() 的调用返回。用于区分是哪个监控项触发了该事件
    uint32_t mask;     // inotify 事件的一位掩码
    uint32_t cookie;   // 唯一的关联 inotify 事件的值 
    uint32_t len;      // 分配给 name 的字节数
    char     name[];   // 标识触发该事件的文件名
}; 

inotify 常用监控事件如下：
IN_ACCESS：文件 被访问时 触发事件，例如 read，execve

IN_ATTRIB：文件属性 发生变化 触发事件。例如 权限 chmod，时间戳 setxattr，链接数 link 等

IN_CLOSE_WRITE：一个文件被打开 写入操作结束，文件被关闭时 触发事件

IN_CLOSE_NOWRITE：一个文件被打开 没有任何写操作，文件被关闭时 触发事件

IN_CREATE：在监控列表下 创建一个文件或目录 时 触发事件，例如 open O_CREAT，mkdir 等

IN_DELETE：在监控列表下 文件或目录 被删除时 触发事件

IN_DELETE_SELF：监控文件或目录 本身被删除时 触发事件，而且，如果一个文件或目录被移到其它地方，比如使用 mv 命令，也会触发该事件，因为 mv 命令本质上是拷贝一份当前文件，然后删除当前文件的操作。此时监控终止，并且将收到一个 IN_IGNORED 事件。

IN_MODIFY：文件 被修改时 触发事件，例如：有写操作（write）或者文件内容被清空（truncate）操作。不过需要注意的是，IN_MODIFY 可能会连续触发多次。

IN_MODIFY_SELF：所监控的文件或目录本身 发生移动时 触发事件

IN_MOVED_FROM：将文件或目录 移除 监控列表 触发事件

IN_MOVED_TO：将文件或目录 移入 监控列表 触发事件

IN_OPEN：文件被打开 触发事件

IN_ALL_EVENTS：监控所有事件

IN_MOVE：IN_MOVED_FROM | IN_MOVED_TO 事件的统称
```
## 2.3 inotify API
```
头文件: #include<sys/inotify.h> 

(1) int inotify_init(void);  

作用：创建一个 inotify 实例并返回一个引用 inotify 实例的文件描述符

返回值：成功 该函数的返回值为一个文件描述符，该文件描述符所指代的文件中将会保存所监控的 文件/目录 所发生的 事件集; 失败: -1

使用示例：int fd = inotify_init();       // fd 为所指的 inotify 实例的监控列表，系统调用 inotify_add_watch() 可以向该 fd 追加新的监控项

(2) int inotify_add_watch(int fd,const char *pathname,uint32_t mask); 

作用：针对fd所指的inotify 实例的 监控列表 追加 新的监控项

参数： fd 为inotify_init的返回值
   
       pathname 监控对象（必须要读的权限，此接口只做一次check, 如果在运行过程中对监控对象的权限进行修改，并不影响继续监控此文件）

       mask 见inotify常用的监控事件

返回值： 成功 返回值为一个用于 唯一指代此 监控项 的fd         失败： < 0 添加此监控项失败; 可能原因: pathname 是否存在、是否有可读权限 || 系统的监控队列是否已满

（3）int inotify_rm_watch(int fd, int wd);

作用：针对fd所指的inotify 实例的 监控列表 删除 wd的监控项【从监听列表删除一个监听文件、目录】

参数： fd 为inotify_init的返回值
 
       wd 为inotify_add_watch的返回值
返回值： 成功0 失败 -1
```
## 2.4 inotify示例
```
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <sys/inotify.h>

#define EVENT_NUM  12

const char *event_str[EVENT_NUM] =
{
	"IN_ACCESS",
	"IN_MODIFY",
	"IN_ATTRIB",
	"IN_CLOSE_WRITE",
	"IN_CLOSE_NOWRITE",
	"IN_OPEN",
	"IN_MOVED_FROM",
	"IN_MOVED_TO",
	"IN_CREATE",
	"IN_DELETE",
	"IN_DELETE_SELF",
	"IN_MOVE_SELF"
};


int inotifyTask(char *argv[]) 
{
	int errTimes = 0;

	int fd = -1;

INIT_INOTIFY:
	fd = inotify_init();
	if(fd < 0)
	{
		fprintf(stderr, "inotify_init failed\n");

		printf("Error no.%d: %s\n", errno, strerror(errno));

		goto INOTIFY_FAIL;
	}
 
	int wd1 = -1;
	int wd2 = -1;

	struct inotify_event *event;

	int length;
	int nread;
	
	char buf[BUFSIZ];
		
	int i = 0;

	buf[sizeof(buf) - 1] = 0;

INOTIFY_AGAIN:
	wd1 = inotify_add_watch(fd, argv[1], IN_ALL_EVENTS);
	if(wd1 < 0)
	{
		fprintf(stderr, "inotify_add_watch %s failed\n", argv[1]);

		printf("Error no.%d: %s\n", errno, strerror(errno));

		if(errTimes < 3)
		{			
			goto INOTIFY_AGAIN;
		}
		else
		{
			goto INOTIFY_FAIL;
		}
	}

	wd2 = inotify_add_watch(fd, argv[2], IN_ALL_EVENTS);
	if(wd2 < 0)
	{
		fprintf(stderr, "inotify_add_watch %s failed\n", argv[2]);

		printf("Error no.%d: %s\n", errno, strerror(errno));

		if(errTimes < 3)
		{
			goto INOTIFY_AGAIN;
		}
		else
		{
			goto INOTIFY_FAIL;
		}
	}
	
	length = read(fd, buf, sizeof(buf) - 1);

	nread = 0;

	// inotify 事件发生时
	while(length > 0)
	{
		printf("\n");
		
		event = (struct inotify_event *)&buf[nread];

		// 遍历所有事件
		for(i = 0; i< EVENT_NUM; i++)
		{			
			// 判断事件是否发生
			if( (event->mask >> i) & 1 )
			{	
				// 该监控项为目录或目录下的文件时
				if(event->len > 0)
				{
					fprintf(stdout, "%s --- %s\n", event->name, event_str[i]);
				}
				// 该监控项为文件时
				else if(event->len == 0)
				{
					if(event->wd == wd1)
					{
						fprintf(stdout, "%s --- %s\n", argv[1], event_str[i]);
					}
					if(event->wd == wd2)
					{
						fprintf(stdout, "%s --- %s\n", argv[2], event_str[i]);
					}
				}
			}
		}
		
		nread = nread + sizeof(struct inotify_event) + event->len;
		
		length = length - sizeof(struct inotify_event) - event->len;
	}

	goto INOTIFY_AGAIN;

	close(fd);

	return 0;

INOTIFY_FAIL:
	return -1;
}

int main(int argc, char *argv[])
{	
	if(argc < 3)
	{
		fprintf(stderr, "Usage: %s path path\n", argv[0]);
		
		return -1;
	}

	if(inotifyTask(argv) == -1)
	{
		return -1;
	}
		
	return 0;
}
```