jumpTable
```
int add (int a, int b) 
{
    return a + b;
}

int sub(int a, int b) 
{
    return a - b;
}

int multi(int a, int b) 
{
    return a * b;
}

int div(int a, int b) 
{
    if(b == 0) {
        return -1;
    }
    return a / b;
}

//定义一个函数指针数组 【即就是JumpTable】
int (*opt_fun[])(int, int) = {add, sub, multi, div};

//通过opt_fun[index](int, int);调用不同的函数，减少了switch case或者 if else分支
```
可变参数
```
double average(int count, ...)
{
    double ans;
    //(1)声明可变参数列表变量
    va_list vl;
    //(2)可变参数列表中，所有的可变参数（count个参数）初始化
    va_start(vl, count);
    for(int i = 0; i < count; i++) {
        //(3)通过va_arg来遍历每一个可变参数
        ans += va_arg(vl, int);
    }
    //(4)清理为 valist 保留的内存
    va_end(vl);
    return ans / count;
}

average(3, 1, 7, 5);        //第一个参数表示可变参数的个数
average(5, 5, 7, 8, 21, 4); //第一个参数表示可变参数的个数
```
getopt函数族
```
(1) getopt函数
函数原型：
    int getopt(int argc, char * const argv[], const char *optstring);
函数解释：
    函数功能 ： 用来解析命令行选项参数，只适用于短选项：-d /root； _**不能解析长选项--arch, --help等**_
    argc:      通过命令行传给main函数参数的个数
    argv:      通过命令行传给main函数参数组成的字符串指针数组
    optstring: 选项字符串。用来告诉getopt可以解析哪些选项，哪些选项需要参数以及函数返回值等（字符后面紧跟一个冒号则需要参数，而两个则表示参数可选） 
    返回值：    如果成功返回选项字母；命令行解析完毕返回-1；
               如果选项未定义，则提示错误信息，并返回'?';
               如果参数缺失，第一个字符是':'则返回':', 否则返回'?'

optstring参数的解释：
    单个字符，表示没有参数

    单个字符紧跟1个冒号，表示必须有参数,格式：-d xxx或者-dxxx

    单个字符紧跟2个冒号，表示参数可选,格式：-dxxx

optstring的实例：
    Char *optstring="ab:c::";

    说明：此选项指定了三个选项，分别为'a'、'b'、'c'。其中

    a选项无需参数，格式：-a即可

    b选项必须有参数，格式：-d xxx

    c选项参数可选，格式：-c ooo

变量名称                 作用

Char *optarg            指向当前选项参数的指针

Int optind              用来记录当前已遍历选项的索引，方便下次调用时直接找到下一个选项

Int opterr              正常情况，解析失败会有错误信息，如果不需要此错误信息，将opterr置0即可

Int optopt              最后一个未知选项

getopt实例如下：

#include <stdio.h>
#include <unistd.h>
#include <getopt.h>
void main(int argc, char **argv)
{
        int flags, opt;

        while((opt = getopt(argc, argv, "ab:c::")) != -1){

                switch(opt){
                case 'a':
                        printf("Input %d parameter is -a=%s\n", optind, optarg);
                        break;
                case 'b':
                        printf("Input %d parameter is -b=%s\n", optind, optarg);
                        break;
                case 'c':
                        printf("Input %d parameter is -c=%s\n", optind, optarg);
                        break;
                default:
                        printf("Not match!!!");
                }
        }

        return ;

}
(2) getopt_long函数族
函数原型如下：
#include <getopt.h>
#define _GNU_SOURCE

int getopt_long(int argc, char * const argv[],
      const char *optstring,
      const struct option *longopts, int *longindex);      
extern char *optarg;  
extern int optind, opterr, optopt;  

参数解释：
  longopts：长选项结构体
  longindex：不为NULL，则指向get_long获得的长选项longopts的下标
  其它：与getopt函数类似。

longopts结构体解释如下:
struct option {
    const char *name;
    int         has_arg;
    int        *flag;
    int         val;
};

const char *name：选项名，前面没有短横线;
int has_arg：
      no_argument，值为0，选项没有参数
      required_argument，值为1，选项需要参数
      optional_argument，值为2，选项参数是可选的
int *flag：
      如果该指针为NULL，那么getopt_long返回val字段的值；
      如果该指针不为NULL，那么会使得它所指向的结构填入val字段的值，同时getopt_long返回0
int val：
      如果flag是NULL，那么val通常是个字符常量，如果短选项和长选项一致，那么该字符就应该与optstring中出现的这个选项的参数相同；

实例如下：
#include <stdio.h>
#include <unistd.h>
#include <stdlib.h>
#define _GNU_SOURCE
#include <getopt.h>
#include <string.h>
int intchar(char * s){
	int i=0,sum=0;	
	while (s[i]){
		sum=10*sum+s[i]-'0';
		i++;
	}
	return sum;
}
int main(int argc, char *argv[])
{
	int opt;
	struct option longopts[] = {
	{"add", 1, NULL, 'a'},
	{"square", 1, NULL, 's'},
	{"list", 1, NULL, 'l'},
	{0,0,0,0}
	};
	int n,m,sum;
	while((opt = getopt_long(argc,argv,":a:s:l:",longopts,NULL))!=-1){
		switch(opt){
			case 'a':
				n=intchar(optarg);
				m=intchar(argv[optind]);
				printf("option: a, %d+%d=%d\n",n,m,n+m);
				break;
			case 's':
				sum=intchar(optarg);
				printf("option: s, %d*%d=%d\n",sum,sum,sum*sum);
				break;
			case 'l':
				printf("file is:%s\n", optarg);
				break;
			case ':':
           			printf("option needs a value\n");
				break;
			case '?':
			      printf("unknown option: %c\n", optopt);
			      break;
		}
        }
	exit(0);
}
实例的需求：
编写一个小程序，该程序可以接受以下选项，并完成相应的功能。

--add或-a选项，将该选项后的两个参数相加，并输出结果；
--square或-s选项，求该选项后的参数的平方，并输出结果；
--list或-l选项，直接输出该选项后带的参数；
能识别出错误选项，并给出提示信息；

验证需求：
$./myprog --square 5 --add 2 7 --list filea -d
option：s，5*5=25
option：a，2+7=9
file is :filea
unknow option:d

$./myprog --a 4 6 --s 3 --l fileb.c -x
option：a，4+6=10
option：s，3*3=9
file is :fileb.c
unknow option:x
(3) 两个函数的区别
getopt_long函数是getopt函数另一种版本，它可以接受长选项命令。
```