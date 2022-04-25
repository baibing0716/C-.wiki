# 智能指针shared_ptr
### 1. shared_ptr的作用：
  多个指针变量共享特定的内存空间
### 2. 内部采用引用计数，详见如下图
![](https://img-blog.csdnimg.cn/5f693d90c02c4a9ab4d888be04f83e0f.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2NwcF9sZWFybmVy,size_16,color_FFFFFF,t_70#pic_center)
<hr/>

解释：对于特定内存的shared_ptr内部有一个atomic的计数器，每有一个shared_ptr指向该内存结构则count++ <br/>

### 3.shared_ptr用法实例 <br/>
```
//两个类型的定义 
class Person
{
public:
    Person(int v) {
       this->no = v;
       cout << "构造函数 this->no = " << this->no << endl;
    }
    ~Person() {
       cout << "析构函数 this->no = " << this->no << endl; 
    }
private:
    int no;
};
class Destruct
{
public:
   void operator()(Person *p) {
       cout << "仿函数 删除内存." << endl;
       delete p;
   }
};
```

### 4. shared_ptr的各种方法
**4.1 引用计数的使用---调用use_count函数可以获得当前托管指针的引用计数。**
**4.2 shared_ptr智能指针的构造**
**4.3 初始化 及 赋值**
**4.4 主动释放对象、重置**
**4.5 交换**