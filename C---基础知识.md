![进程](https://img-blog.csdnimg.cn/20210629102923189.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2xhbmRpc2h1,size_16,color_FFFFFF,t_70)
![虚拟地址空间](https://img-blog.csdnimg.cn/img_convert/c0c88d6d90ed2c3cb3ba04435dc0617f.png)
![space](https://img-blog.csdnimg.cn/img_convert/7785e24fedd751db12a2d30efb1de64a.png)
> 虚拟地址空间是不存在的，是人为想象的；本质是 当程序被加载的时候，就会产生一个虚拟内存，程序结束，虚拟地址空间就会结束；<br/>
> 虚拟地址空间size 由OS决定，通常情况下32位OS的虚拟地址空间的size = 4G<br/>
> 程序load的时候，虚拟地址空间 通过MMU 映射到 真实的内存      （指针变量其实是指的虚拟地址空间的地址，当虚拟地址指针访问内存是，CPU将其转化为物理地址）<br/>
> MMU优点： （1）进程隔离，更好包含系统的安全运行  （2） 屏蔽了物理差异带来的麻烦，方便OS和编译器对进程地址和指令的重排、优化<br/>
<hr/>
传递指针的地址：当需要在函数内修改指针本身的值(即指针的地址)时，就需要使用二级指针。

动态分配内存：使用二级指针可以在函数内动态分配内存，并且可以将分配的内存地址返回给调用函数。

使用指针数组：使用二级指针可以定义指向指针的指针数组。

使用指向指针的指针实现二维数组：使用二级指针可以定义一个指针，该指针指向一个包含整型值的指针数组。

其他：二级指针还有其他应用，例如可以用来实现可变参数函数、链表等。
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
   int* ptrval = nullptr;                                                        // 局部指针变量  指向为 0x0000000

   cout << "主函数 局部指针变量所指的地址 [ptr] "  << ptrval  << endl;

   cout << "主函数 局部指针变量的地址     [&ptr]："<< &ptrval << endl;

   getNewAddr(ptrval);                                                           // int* ptr = ptrVal; 传递参数的时候，他们仅仅指向了同一个地址而已

   cout << "调用getNewAddr之后 [ptr] " << ptrval << endl;

   cout << "解引用指针变量 即 获取指针变量所指的内容 [*ptr] " << *ptrval << endl;      // 引发崩库

   getchar();
   return 0;
}
输出结果：
主函数 局部指针变量所指的地址 [ptr] 0
主函数 局部指针变量的地址     [&ptr]：0x7ffe3a353b80
对形参ptr取地址&ptr = 0x7ffe3a353b68
对形参ptr new之前地址 before_ptr = 0
对形参ptr new之后地址 after_ptr = 0x559096f74280
调用getNewAddr之后 [ptr] 0
Segmentation fault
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
# 二. 一级指针和二级指针传参的区别 
```
一级指针两个函数之间共享的是【实参指针指向的内容（data）】
二级指针两个函数之间共享的是【实参的地址另一个指针】，如果共享了指针的话，就能传递任意结构的数据
```
# 三、指针函数的引入问题和思考
## 3.1 简单函数的引入
```
char* getStr()
{
    char dst[20];
    strcpy(dst, "hello");
    return dst;                    // 返回值为局部变量的地址 原因dst的生命周期只在该函数内有效
}
int main(int argc, char** argv)
{
   printf("-----%s-----", getStr());
   return 0;
}
编译警报：
warning: function returns address of local variable [-Wreturn-local-addr]
-----null-----
```
<hr/>

## 3.2 如果对不明显的nullptr地址操作会引入段错误
```
char* getStr()
{
    char dst[20];
    strcpy(dst, "hello");
    return dst;                    // 返回值为局部变量的地址（栈上数据） 原因dst的生命周期只在该函数内有效
}
int main(int argc, char** argv)
{
   printf("-----%s-----", getStr()); 
   char* ptr = getStr();          // assign 不会报错
   (*ptr)++;                      // 会报错 segmentation fault
   puts(ptr);                     // 会报错
   return 0;
}
// 对一个空地址进行操作会发生段错误
```
<hr/>

## 3.3 解决以上引入的问题
```
(1) dst数组声明为全局变量、静态局部变量、常量字符串（全局区和静态区 生命周期整个进程结束）

(2) dst数组的内存分配在堆上 （程序员自己释放）
char* getStr()
{
    static char dst[20];
    strcpy(dst, "hello");
    return dst;                    // 返回值为静态局部变量的地址（静态数据去） 生命周期：整个进程
}
int main(int argc, char** argv)
{
   printf("-----%s-----", getStr()); 
   char* ptr = getStr();          
   (*ptr)++;                      
   puts(ptr);                     // iello
   return 0;
}
```
<hr/>

## 3.4 指针函数应用举例
```
// 对原串进行了修改删除空格 抽取字符
char* delspace(char* srcStr)
{
    // 采用快慢指针的思路 fast探路 
    char* head = srcStr;                  // 保存原串的头指针以便返回值
    char* fast = srcStr;                  
    while(*fast) {
        if ((*fast) != ' ') {
           *srcStr= *fast;               // 当发现不是空格*src的字符 被*fast的字符由起始点开始覆盖
           srcStr++;                     // 这三句话可由一句话代替 (1)*srcStr++ = *fast++;  (2)*(srcStr++) = *(fast++);
           fast++;  
        } else {
            fast++;
        }
    }
    *srcStr= '\0';
    return head;                       // 因为覆盖的时候从index = 0的时候开始覆盖的 所以head能够保存其修改后字符串结果
}
int main()
{
    // 此时char* 所表示的指针变量指向的区域为只读（因为srcStr原本指向字符串常量，所以srcStr指向的内存区域为只读的）
    // 但char[]所对应的内存区域总是可写的
    char* srcStr = "   how   are you     ";      // char srcStr[] = "   how   are you     ";则不会报错
    puts(delspace(srcStr));                      // 段错误 因为上一句 srcStr为指针而非数组 
    puts(srcStr);
    return 0;
}
输出：
howareyou
howareyou

总结： char* 和 char[]指向字符串的时候， char* 表示的是在内存中只读  char[] 表示的是在内存中可以修改
     
       （1）只读 意味着不能对其进行任何字符赋值修改

       （2）只读 意味着不能对其进行 指针的运算 p++  p + 2等操作

        (3) 是否可以修改指针的指向性
            char str1[] = "hello";
            char *str2 = "world";
 
            str2 = str1;                     // 可以修改指针指向的位置
            str2[0] = 'a';                   // 可以修改指针指向的位置上的字符数据

            char str1[] = "hello";
            char str2[] = "world";
 
            str2 = str1;                     // XXXXXXXXXXX 不可以修改数组指针的指向
            str2[0] = 'a';                   // 可以修改数组指针指向的位置上的字符数据
 
```
## 3.5 传递参数的是左值
```
void test(int* p1)                      # p1 = p
{
   int* q =(int*)malloc(sizeof(int));
   p1 = q;
   free(q);
   printf("testfunc: addr %p\r\n", p1);
}

int main(int argc, char** argv)
{
    int *p = NULL;
    test(p);
    printf("addr %p\r\n", p);              # 结果为null 因为p是左值 
    return 0;
}

```
# 四、为什么禁用拷贝构造函数、赋值构造函数
```
(1) 
    浅拷贝问题，默认的拷贝构造函数、赋值构造函数存在浅拷贝问题
(2) 
    基类拷贝问题

// 浅拷贝问题
class Base {
public:
    Base(int val) : m_Val(val), m_ptr(new char[20]){}
    virtual ~Base(){ delete m_ptr };
private:
    int   m_val;
    char* m_ptr;
};

解释：
    编译器自动添加的Base(const Base& obj){ *this = obj; }, 浅拷贝导致this指针对象、obj指针对象指向的m_ptr的内存是同一块，故析构时存在double-kill的问题

解决方式：
   （1）自定义拷贝构造函数, 对新的this对象，重新申请新的m_ptr的内存
   （2）将m_ptr托管给智能指针 std::shared_ptr<char> m_ptr;
    (3) Base(const Base& obj) = delete;
        Base& operator=(const Base& obj) = delete;

\\ 基类的拷贝构造问题
class Base {
public:
    Base() {
        cout << "construct Base Class" << endl;
    }
    virtual ~Base() {
        cout << "destruct Base Class" << endl;
    }
};

class Derived final: public Base {
public:
    Derived() {
        cout << "construct Derived Class" << endl;
    }
    ~Derived() {
        cout << "destruct Base Class" << endl;
    }
    void test () {
        cout << "hello world" << endl;
    }
};

int main()
{
    Derived d1;
    Derived d2(d1);        // 调用编译器自动添加的拷贝构造  Derived(const Derived& d) {*this = d; return *this;}
    Derived d3 = d1;       // 调用编译器自动添加的拷贝赋值  Derived& operator=(const Derived& d){*this = d; return *this;}
    d2.test();
    d3.test();
}
输出：
----construct Base Class----    
construct Derived Class
hello world
hello world
destruct Derived Class
----destruct Base Class----     
destruct Derived Class
----destruct Base Class----     
destruct Derived Class
----destruct Base Class----
结论：
（1）只有在栈上创建d1时，会自动调用Base和Derived的构造函数去初始化数据
（2）在call拷贝构造、赋值构造函数时： 并不会调用构造函数
（3）通过call拷贝构造、赋值构造函数创建对象后：会调用析构函数
```
# 五、构造函数
## 5.1 构造函数的调用
```
（1） 当类的一个对象初始化另一个对象的时候； 如：对象赋值、拷贝对象赋值
（2） 函数的参数包含： 类对象， 当形参和实参结合的时候，拷贝构造函数会被调用
（3） 函数的返回值：类对象     函数调用完成后，拷贝构造函数会被调用
```
<hr/>

## 5.2 构造函数为什么不能声明为virtual
```
（1）  virtual A(){};  

错误的根本原因如下：

在class中所有被声明为virtual的函数都由一个虚函数指针【vptr】-----虚函数表【vtable】管理， 

由虚函数构造成的表来进行动态的绑定（virtual虚函数表为运行时绑定），

而vptr-vtable是存在于实例化的对象中， 也就是vptr-vtable存在依赖于具体的对象已存在； 

（2）  virtual修饰成员函数的意义： 对象（抽象类对象、父类对象、子类对象等等）动态行为

虚函数的作用：多态  （时间线后）

构造函数：创建对象时 （时间线前），

虚构造函数错误点：创建对象 虚函数的机制还没有生成，所以构造函数不能声明为虚函数

```
## 5.3 构造函数的本质
```
构造函数的本质：只是仅仅对数据初始化

创建对象：（1）分配内存（栈或堆） （2）调用构造函数进行初始化
class Base {
public:
    Base() {
        cout << "----construct Base Class----" << endl;
    }
    virtual ~Base() {
        cout << "----destruct Base Class----" << endl;
    }
    Base(const Base& b) {
        cout << "基类拷贝构造函数" << endl;
        // (1) 首先为this的地址重新分配内存空间
        this->m_buf = new char[256];
        strcpy(this->m_buf, b.m_buf);
        this->m_val = b.m_val;
    }
    Base& operator= (const Base& b) {
        cout << "基类赋值构造函数" << endl;
        this->m_buf = new char[256];
        strcpy(this->m_buf, b.m_buf);
        this->m_val = b.m_val;
        return *this;
    }
protected:
    char* m_buf;
    int   m_val;
};

class Derived final: public Base {
public:
    Derived() {
        cout << "construct Derived Class" << endl;
    }
    ~Derived() {
        cout << "destruct Derived Class" << endl;
    }
    void test() {
        cout << "hello world" << endl;
    }
    Derived(const Derived& b) {
        cout << "子类拷贝构造函数" << endl;
        // (1) 首先为this的地址重新分配内存空间
        this->m_buf = new char[256];
        strcpy(this->m_buf, b.m_buf);
        this->m_val = b.m_val;
    }
    Derived& operator= (const Derived& b) {
        cout << "子类赋值构造函数" << endl;
        this->m_buf = new char[256];
        strcpy(this->m_buf, b.m_buf);
        this->m_val = b.m_val;
        return *this;
    }
};

int main()
{
    Base b1;
    Base b2(b1);
    Base b3 = b1;
}
int main()
{
    Derived d1;
    Derived d2(d1);
    d2.test();
    Derived d3 = d1;
    d3.test();
}
（1）输出：
----construct Base Class----    
基类拷贝构造函数
基类拷贝构造函数
----destruct Base Class----     
----destruct Base Class----     
----destruct Base Class---- 
（2）输出：
construct Derived Class
----construct Base Class----
子类拷贝构造函数
hello world
----construct Base Class----
子类拷贝构造函数
hello world
destruct Derived Class
----destruct Base Class----
destruct Derived Class
----destruct Base Class----
destruct Derived Class
----destruct Base Class---

结论：
（1） 前提 自定义了基类、派生类的拷贝构造函数
（2） 派生类对象发生拷贝，调用了自定义了派生类的拷贝，但未调用自定义的基类的拷贝，而调用的是编译器默认添加的基类拷贝； 这样二次析构会出问题；
```
# 六、虚函数
## 6.1 虚函数的访问方式
```
1. 通过对象名访问； 静态联编， 调用类型取决于定义对象名的类型
                   对象类型基类：调用基类的函数 对象类型子类：调用子类的函数

2. 通过指针访问： 取决于【指针所指类型】而非指针本身的类型无关

3. 引用访问：引用的本质是谁就调用最初的谁定义的函数
```
<hr/>

## 6.2 虚函数指针和虚函数表
```
#pragma once
#include <iostream>
#include <cstdio>
namespace TSTVP {
    class Base {
        public:
            virtual void fun1() {
                std::cout << "Base::fun1111" << std::endl;
            }
            virtual void fun2() {                        
                std::cout << "Base::fun2" << std::endl;
            }
        private:
            int a;
    };

    class Derived : public Base {
        public:
            virtual void fun1() override {              // Base有两个虚函数 只重载了fun1函数
                std::cout << "Derived::fun1111" << std::endl;
            }
            virtual void fun3() {                      // Derived自己独有以下的虚函数与Base类无关
                std::cout << "Derived::fun3333333" << std::endl;
            }
            virtual void fun4() {
                std::cout << "Derived::fun4444444" << std::endl;
            }
        private:
            int b;
    };

    typedef void(*VFPTR)();      // 这样定义函数指针的意义：上面的函数都是这种类型

    void PrintVTable(VFPTR vTable[])
    {
        //打印vptr----vTable的首地址 vTable是一个数组 数组的最后一个元素为null
        std::cout << "vptr addr = " << vTable << std::endl;
        // 打印每一个vTable的地址
        for (int i = 0; vTable[i] != nullptr; i++) {
            printf("第%d个虚函数的地址: %#Xp->", i, vTable[i]);
            VFPTR fun = vTable[i];              // 函数指针变量赋值
            fun();
        }
        std::cout << std::endl;
    }

}

int main()
{
    Base b;
    Derived d;

    // 由于vptr vtable都是在有了绑定着对象的 且vptr 4字节 vtable[i] 4字节
    VFPTR* vBTable = (VFPTR*)(*(int*)&b);
    PrintVTable(vBTable);

    VFPTR* vDTable = (VFPTR*)(*(int*)&d);
    PrintVTable(vDTable);
}
输出：
vptr addr = 0x4051f0
第0个虚函数的地址: 0X403CD0p->Base::fun1111
第1个虚函数的地址: 0X403D04p->Base::fun2

vptr addr = 0x405200
第0个虚函数的地址: 0X403D68p->Derived::fun1111
第1个虚函数的地址: 0X403D04p->Base::fun2
第2个虚函数的地址: 0X403D9Cp->Derived::fun3333333
第3个虚函数的地址: 0X403DD0p->Derived::fun4444444
第4个虚函数的地址: 0X3A434347p->
```
<hr/>

## 6.3 虚函数指针、虚表的总结
```
1. vptr、v-table都是绑定在具体的对象上，即vptr、v-table的创建都是在对象之后

2. vptr的地址是与对象绑定，与v-table的首地址是没有关系的

3. v-table本质是一个数组，最后一个地址为nullptr，类似字符串的结尾'/0', 表示字符串的结尾

4. 子类v-table：（1） 子类重写父类的虚函数     子类v-table中虚函数的地址v-table[index]会被重写成子类的     如Base::fun1
                （2） 子类未重写父类的虚函数   子类v-table中会保存从父类的继承的虚函数地址；               如Base::fun2
                 (3)  子类自己独有的虚函数    存在v-table的后面元素中
```
## 6.4 ==析构函数不是虚函数，多态时为什么子类的析构函数得不到调用==
```
（1） 首先这种情况的虚函数调用是基于基类指针指向子类的对象的情况下（多态）
（2） 若函数非virtual,  则函数的调用会根据指针的类型去解析； 
      若函数virtual,   则函数的调用会根据指针所指的类型去解析；
class Base {
public:
    Base() {
        cout << "Base construct" << endl;
    }
    ~Base() {
        cout << "Base destruct" << endl;
    }
    // 非虚函数
    void fun1() {
        cout << "Base fun1111 no no no rewrite" << endl;
    }
    // 非虚函数但被重写
    void fun2() {
        cout << "Base fun222222222" <<endl;
    }
    // 虚函数但未被重写
    virtual void fun3() {
        cout << "Base fun3333 no no no rewrite" << endl;
    }
    // 虚函数被重写
    virtual void fun4() {
        cout << "Base fun444444444" << endl;
    }
};

class Derived: public Base {
public:
    Derived() {
        cout << "Derived construct" << endl;
    }
    ~Derived() {
        cout << "Derived destruct" << endl;
    }
    // 继承了Base::fun1 (public protected都可以访问)
    // 子类的重写了同名的Base::fun2
    void fun2() {
        cout << "Derived fun222222222" <<endl;
    }
    // 在虚表中保存Base::fun3的地址
    // 虚函数被重写
    virtual void fun4() {
        cout << "Derived fun444444444" << endl;
    }
};
int main()
{
    Base* b = new Derived();
    b->fun1();
    b->fun2();
    b->fun3();
    b->fun4();
    delete b;
}
输出：
Base construct
Derived construct
Base fun1111 no no no rewrite
Base fun222222222
Base fun3333 no no no rewrite
Derived fun444444444
Base destruct
解释：
（1）子类析构函数未被调用，因为非virtual会根据指针类型去加载
（2）fun2虽然被子类重写，但fun2也非virtual根据指针类型还是会调用Base::fun2()
 (3) 被继承的仍可以继续访问 Base::fun1 和 Base::fun3 因为指针的类型是Base*
 (4) virtual且被重写的话 调用Derived::fun4
```
## 6.5 多继承下的vptr和v-table
```
class A
{
    public:
        virtual void a() { cout << "a() in A" << endl; }    
        virtual void b() { cout << "b() in A" << endl; }    
        virtual void c() { cout << "c() in A" << endl; }    
        virtual void d() { cout << "d() in A" << endl; }    
};

class B : public A
{
    public:
        virtual void a() { cout << "a() in B" << endl; }    
        virtual void b() { cout << "b() in B" << endl; }    
};

class C : public A
{
    public:
        virtual void a() { cout << "a() in C" << endl; }    
        virtual void b() { cout << "b() in C" << endl; }    
};

class D : public B, public C
{
    public:
        virtual void a() { cout << "a() in D" << endl; }    
        virtual void d() { cout << "d() in D" << endl; }    
};

解释：
A对象 vptr----->A::a    A::b    A::c    A::d

B对象 vptr----->B::a    B::b    A::c    A::d

C对象 vptr----->C::a    C::b    A::c    A::d

D对象 
(1) B::vptr----->D::a    B::b    A::c    D::d

(2) C::vptr----->D::a    C::b    A::c    D::d

总结：
  继承了几个类就有几个虚函数指针
```