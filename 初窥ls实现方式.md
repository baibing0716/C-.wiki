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