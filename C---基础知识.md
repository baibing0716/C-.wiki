# 一、两个经典的例子---二级指针
## 1.1 二级指针可表示指针数组（二维表：如邻接表）
```
\\ 由于传入的命令个数不可知，将传递的cmd存储在string数组中
getCmdArgv(const vector<string>& vecArgs, char** argv)
{
   int argsLens = vecArgs.size();
   char** arrArgv = new char* [argsLen];                       // new 数组指针
   vector<string>::const_iterator it = vecArgs.begin();
   for (; it != vecArgs.end(); it++) {                         // 遍历数组
       string tmpArgs = (*it);                                 // 取出一个单独的字符串    第一次解引用取出的是该指针指向的地址
       arrArgv[i] = new char[tmpArgs.size()];                  // 给每一个子串 申请内容   第二次解引用取出的是数组指向的值  
       memcpy(arrArgv[i], tmpArgs.c_str(), tmpArgs.size());    // 拷贝赋值
       i++;
   }
   for (int i = 0; i < argc, i++) {                            // 先释放每一个子串的内存
       if (argv[i] != nullptr) {
           delete [] argv[i];
           argv[i] = nullptr;
       }
   }
   delete []argv;                                              // 释放二级指针指向的内存
   argv = nullptr;
   return 0;
}
```
## 1.2 二级指针作为参数
### 1.2.1 一级指针作为参数
```
\\ 形参传递 仅仅是赋值，左值仍是左值，右值仍是右值，那么意味这两个值是两个变量
#include <iostream>
using namespace std;

void getNewAddr(int* ptr) 
{
   cout << "对形参ptr取地址&ptr = " << &ptr << endl;

   cout << "对形参ptr new之前地址 before_ptr = " << ptr << endl;
 
   ptr = new int(100);                                                 // 通过形参ptr 想要为实参 申请内存（意味着改变实参的地址指向）并改变其值的话是不可以的

   cout << "对形参ptr new之后地址 after_ptr = " << ptr << endl;
}

int main()
{
   int* ptrVal = nullptr;                                                        // 局部指针变量  指向为 0x0000000
   cout << "主函数 局部指针变量所指的地址 [ptr] "  << ptrVal  << endl;
   cout << "主函数 局部指针变量的地址     [&ptr]："<< &ptrval << endl;
   getNewAddr(ptrVal);                                                           // int* ptr = ptrVal; 传递参数的时候，他们仅仅指向了同一个地址而已
   cout << "调用getNewAddr之后 [ptr] " << ptrVal << endl;
   cout << "解引用指针变量 即 获取指针变量所指的内容 [*ptr] " << *ptr << endl;      // 引发崩库
   getchar();
   return 0;
}
```

# 1.2.2 二级指针作为参数传递
```
#include <iostream>
using namespace std;

void getNewAddr(int** ptr)                                                        // (1) 形参类型为二级指针 void getNewAddr(int*& ptr) 指针的引用 
{
   cout << "对形参ptr取地址&ptr = " << &ptr << endl;

   cout << "对形参ptr new之前地址 before_ptr = " << ptr << endl;
 
   *ptr = new int(100);                                                           // (2) 申请内存 通过形参想改变实参的地址

   cout << "对形参ptr new之后地址 after_ptr = " << ptr << endl;
}

int main()
{
   int* ptrVal = nullptr;         // 局部指针变量  指向为 0x0000000
   cout << "主函数 局部指针变量所指的地址 [ptr] "  << ptrVal  << endl;
   cout << "主函数 局部指针变量的地址     [&ptr]："<< &ptrval << endl;
   getNewAddr(&ptrVal);                                                           // (3) 传入空指针的地址 int** ptr = &ptrVal;
   cout << "调用getNewAddr之后 [ptr] " << ptrVal << endl;
   cout << "解引用指针变量 即 获取指针变量所指的内容 [*ptr] " << *ptr << endl;       // 输出 100
   getchar();
   return 0;
}
```
# 1.3 对于以上例子的总结
```
一级指针的传递： 只是传了一个地址copy，如果仅仅只是为了通过形参来修改实参的内容，则传递一个实参地址的copy是ok的

二级指针的传递意义{指针引用也可}：被调用函数（1）修改原实参的地址；（2）或重新分配实参内存空间的话；必须传递二级指针或指针的引用

#include<iostream>

using namespace std;

void modify(int* ptr)
{
    *ptr = 30;
    cout << "形参地址 ptr = " << ptr << endl;
}

int main()
{
    int  var = 20;
    int *p = &var;
    cout << "实参的地址 p = " << p << endl;
    modify(p);
    cout << "old var = 20 After modify var = "<<var <<endl;
    return 0;
}

输出结果：
实参的地址 p = 0x7ffdd581de5c
形参地址 ptr = 0x7ffdd581de5c
old var = 20 After modify var = 30
解释： 
(1) 可以通过实参地址拷贝，修改实参内容，所以输出结果为30
(2) 实参指针存的内容的拷贝给形参一份，所以两个指针值相同 int* ptr = p;  
(3) 如果修改了ptr的地址 然后修改内容，并不会对实参p产生任何影响
```
# 二. 一级指针两个函数之间共享的是【实参指针指向的内容（data）】
# 三. 二级指针两个函数之间共享的是【实参的地址另一个指针】，如果共享了指针的话，就能传递任意结构的数据