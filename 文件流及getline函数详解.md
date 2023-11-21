> 遗留问题 在示例Read中 统一读取的时候，为什么最后一行数据会被读取两次
# 一、getline函数详解
## 1.1 getline在不同文件中相同点、不同点
```
(1) #include <iostream> 头文件中

    作用：读入一行字符串，可以带空格等特殊字符串，遇到换行符终止，

          保存的str第二个参数类型是char* 类型

(2) #include <string> 头文件中

    作用：读入一行字符串，可以带空格等特殊字符串，遇到换行符终止;

          传入的第一个参数是stream，保存的str第二个参数类型是string类型
```
## 1.2 iostream头文件中的getline
```
重载形式如下：
（1）basic_istream& getline(char_type* str, std::streamsize cnt);                       # 等价于getline(s, n, '\n');   默认的分隔符'\n'

（2）basic_istream& getline(char_type* str, std::streamsize cnt, char_type delim);      # 只支持单个字符作为分隔符（只支持ASCII中一个字符作为分隔符）

参数解释：
str:  指向存储字符串的起始地址

cnt:  字符串的size

delim：分割符 【分隔符会被读取但不会被save】

函数解释：
cin.getline(str, 100, ',');               # 从标准输入中读取至多100个字符【100个字符包含结束符标记'\n'】,保存到str的字符数组中，
                                          # 在读取过程中若遇到(1)分隔符',' (2)终止符'\n' (3)读取字符长度达到设定的cnt  读取终止
                                          # 读取分割符会被读取，但不会被保存到str字符数组中

【示例】：
char s1[100], s2[100];
// 第一种方式的重载
cin.getline(s1, 100);
cout << s1 << endl;                       # 输出aa

// 第二种方式的重载
cin.getline(s2, 100, ',');             
cout << s2 << endl;                       # 输出aa
cin.getline(s2, 100, ',');          
cout << s2 << endl;                       # 输出bb
```
## 1.3 string头文件中的getline
```
重载形式如下：
istream& getline(istream& is, string& str, char delim);

istream& getline(istream&& is, string& str, char delim);

istream& getline(istream& is, string& str);                                # 同上类似istream& getline(istream& is, string& str, '\n'); 默认的分隔符为'\n'

istream& getline(istream&& is, string& str);                               # 同上类似istream& getline(istream&& is, string& str, '\n');

参数解释：
is:     数据来源的流

str：   保存数据的字符串

delim:  分隔符

函数解释：

与iostream中的getline不一致的地方是将输入流is作为第一个参数进行了传递

【示例】：
string str;
getline(cin, str);           # string中getline函数
cout << str << endl;         # 假定标准输入的字符串为 aa,bb,cc
getline(cin, str, ',');
cout << str << endl;         # 输出的结果为aa
```
## 1.4 C语言对于目录流的定义
```
struct dirent
{
   long d_ino;                  // 索引节点号 inode number 
   off_t d_off;                 // 在目录文件中的偏移
   unsigned char d_type;        // 文件类型
   char d_name [NAME_MAX+1];    // 文件名，最长255字符 
   unsigned short d_reclen;     // 文件名长
};

struct __dirstream
{
    void*   __fd;                     // 目录的fd指针
    char*   __data;                   // 目录块数据
    int     __entry_data;             // 对应于`__data'条目编号
    char*   __ptr;                    // 当前块的进入指针
    int     __entry_ptr;              // 对应于`__ptr'条目编号
    size_t  __allocation;             // 当前块的分配内存空间
    size_t  __size;                   // 有效内存
    __libc_lock_define (, __lock)     // 当前结构的互斥锁
};

typedef struct __dirstream DIR;
----------------------------------------
d_type的取值：

DT_BLK                          块设备

DT_CHR                          字符设备

DT_DIR                          目录

DT_LNK                          软链接

DT_FIFO                         管道

DT_REG                          普通文件

DT_SOCK                         套接字

DT_UNKNOWN                      未知
```
## 1.5 对目录操作
```
头文件： #include <unistd.h>
        #include <sys/types.h>
        #include <dirent.h>

(1) 获取当前进程PID的工作目录

char *getcwd(char *buf, size_t size);
参数：
    buf：缓冲区，存储当前的工作目录
    size：缓冲区大小
返回值：
    成功：buf中保存当前进程工作目录位置
    失败：NULL，, 并设置 errno

(2) 修改当前进程PID的工作目录

int chdir(const char *path);

参数：
    path：切换的路径
返回值：
    成功：0
    失败：-1, 并设置 errno

(3) 打开目录

DIR *opendir(const char *name);
参数：
    name：目录名
返回值：
    成功：返回指向该目录结构体指针，理解为目录流信息
    失败：NULL, 并设置 errno

(4) 读取目录

struct dirent *readdir(DIR *dirp);
参数：
    dirp：opendir 的返回值
返回值：
    成功：目录结构体指针，指针代表读取到的文件的信息
    失败：读取到目录信息流末尾或者读取失败了，返回NULL, 并设置 errno

(5) 创建目录
int mkdir(const char *pathname, mode_t mode);
参数：
	pathname: 创建的目录的路径
	mode: 权限，八进制的数
返回值：
    成功：0
    失败：-1, 并设置 errno

(6) 重命名文件或目录
#include <stdio.h>
int rename(const char *oldpath, const char *newpath);
功能：把oldpath的文件名改为newpath，即修改目录名
参数：
oldpath：旧文件名
newpath：新文件名
返回值：
成功：0
失败：-1, 并设置 errno

(7) 关闭目录
int closedir(DIR *dirp);
参数：
    dirp：opendir返回的指针
返回值：
    成功：0
    失败：-1, 并设置 errno

```
# 二、文件流对象操作
## 2.1 C++中IO流、文件流、字符串流之间的关系
![](https://img-blog.csdnimg.cn/20200205123355748.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2NwcF9sZWFybmVy,size_16,color_FFFFFF,t_70)

## 2.2 文件流对象的定义和文件流对象执行流程
```
#include <fstream>

ifstream in;                 // 定义一个文件输入流对象----通俗的说 in用来read文件

ofstream out;                // 定义一个文件输出流对象----out用来write文件

fstream  iofile;             // 定义一个输入输出文件流对象----既可以read文件也可write文件


（1） 定义如上的文件流对象

（2） 通过流对象打开文件

（3） 通过流对象对文件进行读写

（4） 通过流对象关闭文件
```
## 2.3 文件流的OP
### 2.3.1 open函数
```
open函数
/*
    作用：打开文件
    参数：
          filename: 字符型指针 指定要打开的文件名
          mode：    打开文件的方式（默认是以文本方式打开文件）
          access:   指定了文件系统的属性，一般取默认值即可
    返回值：无  
*/
void open(const unsigned char* filename, int mode,  int access=filebuf:openprot);

对于mode取值通常有如下的组合
ios::in|ios::out               表示以读写的方式打开文件（默认以文本方式打开文件）
ios::in|ios::binary            表示以二进制读的方式打开文件
ios::out|ios::binary           表示以二进制写的方式打开文件
ios::in|ios::out|ios::binary   表示以二进制读写的方式打开文件

还有一些不常见的mode取值
ios::app                       表示以追加的方式打开文件，若文件不存在，则创建
ios::in                        表示以读的方式打开文件，  若文件不存在，报ERROR        xxxxxx
ios::out                       表示以写的方式打开文件，  若文件不存在，则创建
ios::trunc                     表示清除文件的所有内容,   若文件不存在，则创建
ios::binary                    表示以二进制的方式打开文件
ios::nocreate                  表示打开一个已有的文件，  若文件不存在，报ERROR        xxxxxx
ios::noreplace                 若打开的文件已存在，                   报ERROR        xxxxxx

对于文件流的默认mode如下：
ifstream   mode默认 ios::in
ofstream   mode默认 ios::out|ios::trunc
fstream    mode默认 ios::in|ios::out|ios::app

通常用法：
fstream fs;
fs.open("demo.txt");
if (!fs.is_open()) 
{
    cout << "文件打开失败" <<endl;
    // 打开文件失败的处理
}
```
### 2.3.2 文件读写
```
（1） 读写文本文件

（2） 读写二进制文件

（3） 随机文件读写
```
<hr/>

```
(1) 读写文本文件

写入：  (I) operator<<       (II) ostream& put(int);           // int类型的参数表示写入的字节数

读出：  (I) operator>>       (II) int get();          (III) istream& get(int); 

       (IV) istream& get(char*, int cnt, char delim);  (V)istream& getline(char*, int cnt);

----------------------------------------------------------------------------------------------------------

(2) 读写二进制文件---------对于具备特定格式的文件可以采用此种方式一次读取，然后解析buffer; 比如满足结构体数组格式的文件

仅一种方式写入： ostream& write(const char* buffer, int len);

仅一种方式读出： ostream& read(const char* buffer, int len);

----------------------------------------------------------------------------------------------------------

（3）随机文件的读写

输入流操作：
tellg();                            // 返回当前的文件输入流指针的位置
seekg(绝对位置);                    // 输入流文件指针绝对偏移
seekg(相对位置, 参照位置);          // 输入流的文件指针相对偏移

输出流操作：
tellp();                            // 返回当前的文件输出流指针的位置
seekp(绝对位置);                    // 输出流文件指针绝对偏移
seekp(相对位置, 参照位置);          // 输出流的文件指针相对偏移

参照位置如下：
ios::begin  =  0
ios::cur    =  1
ios::end    =  2

示例：
infile.seekg(100);                 // 输入流文件指针从前移动100个字节
infile.seekg(-50, ios::cur);       // 输入流文件指针从后移动50个字节
```
### 2.3.3 关闭文件
```
infile.close();                     // 通过流关闭文件即可
```
### 2.4 写文件示例
```
#include <iostream>
#include <fstream>
#include <string>
using namespace std;
int main()
{
    string name;
    int age;

    ofstream os;
    os.open("text.txt", ios::out | ios::trunc);
    if (!os.is_open()) {
       cout << "open file text.txt failed." << endl;
       return -1;
    }
    while (1) {
       if (cin.eof()) {                         // 用Ctrl + Z模拟流的结束
          break;
       }
       cout << "pls input name: ";
       cin >> name;

       //os << name << "\t";           

       cout << "pls input age: ";
       cin >> age;

       //os << age << endl;

        os << name << "\t" << age << endl;     // 这一句可以被注释掉的两句进行替换

    }
    os.close();
    return 0;
}
```
### 2.5 读文件示例
```
#include <iostream>
#include <string>
#include <fstream>

using namespace std;


int main()
{
    ifstream in;
    string name;
    int age;
    in.open("text.txt");
    if (!in.is_open()) {
       cout << "open file text.txt failed" << endl;
       return -1;
    }
    while (1) {
       if (in.eof()) {                                ## 这里是文件流结束的时候
           break;
       }
       in >> name;
       cout << name << "\t";

       in >> age;
       cout << age << endl;
       // cout << name << "\t" << age << endl;        ## 如果用这行进行读取的话，最后一行数据会被读取两遍

    }
    in.close();
    system("pause");
    return 0;
}
```
## 2.6 统计某个目录下所有DT_REG的个数
```
#include <sys/types.h>
#include <dirent.h>
#include <stdio.h>
#include <string.h>
#include <stdlib.h>

int getFileNum(const char * path);
int main(int argc, char * argv[]) {
    if(argc < 2) {
        printf("%s path\n", argv[0]);
        return -1;
    }
    int num = getFileNum(argv[1]);
    printf("普通文件的个数为：%d\n", num);
    return 0;

}

// 用于获取目录下所有普通文件的个数
int getFileNum(const char * path) {

    // 1.打开目录
    DIR * dir = opendir(path);
    if(dir == NULL) {
        perror("opendir");
        exit(0);
    }

    struct dirent *ptr;
    // 记录普通文件的个数
    int total = 0;
    while((ptr = readdir(dir)) != NULL) {
        // 获取名称
        char * dname = ptr->d_name;
        // 忽略掉. 和..
        if(strcmp(dname, ".") == 0 || strcmp(dname, "..") == 0) {
            continue;
        }

        // 判断是否是普通文件还是目录
        if(ptr->d_type == DT_DIR) {
            // 目录,需要继续读取这个目录
            char newpath[256];
            sprintf(newpath, "%s/%s", path, dname);
            total += getFileNum(newpath);
        }
        if(ptr->d_type == DT_REG) {
            // 普通文件
            total++;
        }
    }
    // 关闭目录
    closedir(dir);
    return total;
}
```