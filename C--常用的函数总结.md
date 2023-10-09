# 常用算法函数
```
https://blog.csdn.net/qq_37529913/article/details/126005866
```
# 1. 对数计算函数
```
exp(n) 计算e的n次方 

log(n) 计算以e为底n的对数  

log10(n) 计算以10为底n的对数
```
# 2. 统计计算
```
count(v.begin(), v.end(), searchValue) 在序列中统计searchValue在区间出现的次数

count_if(v.begin(), v.end(), cmpFun)   在序列中统计某个谓词匹配的次数---可以为一个结构数组中统计某个字段大于10的结构有几组
bool cmpFun(int value) 
{
   return value > 10;
}
```
# 3.浮点数
```
fpclassify(arg) 将浮点arg 分类成如下的几个宏
(1) FP_INFINITE    无限  1.0 / 0.0
(2) FP_NAN         NAN   0.0 / 0.0
(3) FP_NORMAL      正规
(4) FP_ZERO        0
(5) FP_SUBNORMAL   次正规 不常用
```
# 4. 幂运算
```
重载的形式：(返回值类型只能为 double、 long double、 float三种)
 double pow(double x, int y)
 float pow(float x, float y)
 float pow(float x, int y)
 long double pow(long double x, long double y)
 long double pow(long double x, int y) 
res = x^y; (表示x的y次方)

开方的运算:
float sqrt(float x);
double sqrt(double x);

如果要对一个int x进行开方
格式 int res = (int)sqrt(x + 1.0);             或者 int res = (int)sqrt(x * 1.0);

判断一个数是不是质数
bool isPrimeNum(int x)
{
    int end = (int)sqrt(1.0 * x);
    for (int i = 2; i <= end; i++)           // 判断的终止条件为什么是end，因为一个数的最大因子不可能超过本身的一半
    {
        if (n % i == 0) {
            return false;   
        }
    }
    return true;
}
```
# 5. 取路径名、取文件名
```
#include <libgen.h>
#include <stdio.h>
int main()
{
    char* file[] = {
         "usr/local/nginx/conf/nginx.conf",
         "./a.out",
         "/usr/include/libgen.h",
         NULL
    };

    char** filename = file;
    while((*filename)) {
        printf("basename(\"%s\") = %s\n", *filename, basename(*filename));
        *filename++;
    }
    return 0;
}
输出结果：
basename("usr/local/nginx/conf/nginx.conf") = nginx.conf
basename("./a.out") = a.out
basename("/usr/include/libgen.h") = libgen.h
```
<hr/>

```
#include <libgen.h>
#include <string.h>
#include <stdio.h>

int main()
{
    char* file[] = {
         "usr/local/nginx/conf/nginx.conf",
         "./a.out",
         "/usr/include/libgen.h",
         NULL
    };
    char buff[1024] = {0};
    int i = 0;
    while(file[i] != NULL) {
        strncpy(buff, file[i], strlen(file[i]));
        printf("dirname(\"%s\") = %s\n", file[i], dirname(buff));
        memset(buff, 0, sizeof(buff));
        i++;
    }
    return 0;
}
输出结果：
dirname("usr/local/nginx/conf/nginx.conf") = usr/local/nginx/conf
dirname("./a.out") = .
dirname("/usr/include/libgen.h") = /usr/include
```
# 6. C++常用函数
```
// 以下的函数头文件 #include <algorithm>
(1) lower_bound()---------------前置条件查找区间有序（ >= ）

格式1：ForwardInterator lower_bound(ForwardInterator first, ForwardInterator last, const T& val);              
# 在[first, last)区间内查找第一个 >= val的it
    
格式2：ForwardInterator lower_bound(ForwardInterator first, ForwardInterator last, const T& val, Compare comp);

# 在[first, last)区间内查找第一个不符合comp的it

vector<int> v{1, 2, 3, 4, 5};

int *p = lower_bound(v, v + v.size(), 3);                  # *p = 3
 
(2) upper_bound()-----前置条件查询区间有序（ > ）

格式1：ForwardInterator upper_bound(ForwardInterator first, ForwardInterator last, const T& val);              

# 在[first, last)区间内查找第一个 > val的it
    
格式2：ForwardInterator upper_bound(ForwardInterator first, ForwardInterator last, const T& val, Compare comp);

# 在[first, last)区间内查找第一个不符合comp的it

(3) equal_range()----------前置条件查询区间有序, 在指定范围(first, last]查找等于val的所有元素

格式1：pair<ForwardInterator, ForwardInterator> equal_range(ForwardInterator first, ForwardInterator last, const T& val); 
     
格式2：pair<ForwardInterator, ForwardInterator> equal_range(ForwardInterator first, ForwardInterator last, const T& val, Compare comp); 

返回值： pair<ForwardInterator, ForwardInterator>详解

（a）pair<first, second>中的 first指向该区间[first, last)中第一个 = val的元素

（b）pair<first, second>中的 second指向该区间[first, last)中第一个 > val的元素

(4) binary_search()--------前置条件查询区间有序, 查询是否包含某个元素，返回值bool

格式1： bool binary_search(ForwardInterator first, ForwardInterator last, const T& val);                    # 存在则返回true

格式2： bool binary_search(ForwardInterator first, ForwardInterator last, const T& val, Compare comp);      # val存在满足在区间内的规则 返回true

(5) max_element() ----------查找[first, last)区间内最值的it
格式1： ForwardInterator max_element(ForwardInterator first, ForwardInterator last);

格式2： ForwardInterator max_element(ForwardInterator first, ForwardInterator last, Compare comp);

通常用法：（vector中最大值、最小值索引）
       int maxIndex = max_element(v.begin(), v.end()) - v.begin(); 
       int minIndex = min_element(v.begin(), v.end()) - v.begin();
(6) min_element()
同上
       对于数组 int arr[] = {1, 2, 3, 4, 5};
       int maxIndex = max_element(a, a + a.size()) - a;
       int minIndex = min_element(a, a + a.size()) - a;
```
# 7. C++字符串处理erase函数、substr函数、find函数
```
(1) 格式1: erase(pos, len);      删除起始位置：pos   删除从起始位置算长度：len

(2) 格式2：erase(pos)            删除起始位置：pos   删除到最后

(3) 格式3：erase(first, last)    删除区间[first, last) 删除的区间的内容
```
<hr/>

```
(1) 格式1：substr()             s2 = s1.substr()  拷贝字符串

(2) 格式2：substr(pos)          s2 = s1.substr(5) 从第5个字符拷贝到最后

(3) 格式3：substr(pos, len)     s2 = s1.substr(5, 3) 从第5个字符拷贝3个字符
```
<hr/>

```
处理字符串查找的find 函数的返回值 成功返回第一次出现的pos 失败 string::npos
(1) size_t find(const string& substr, size_t pos = 0);                 # 默认从字符串的起始位置查找

(2) size_t find(const char* substr, size_t pos = 0);                   # 查找的子串的类型const char*

(3) size_t find(const char* substr, size_t pos = 0, size_t n);         # 从pos开始查找 查找长度为n字符数组

(4) size_t find(char c, size_t pos = 0);                               # 查找单个字符
```
<hr/>

```
通用的查找函数find
格式: ForwardInterator find (ForwardInterator first,  ForwardInterator last, const T& val);         # 在区间查找特点值返回值为迭代器

格式：ForwardInterator serach(ForwardInterator srcfirst, ForwardInterator srclast,                  # 查找子串中特定子串在源串中特定源串
                              ForwardInterator dstfist, ForwardInterator dstlast);
```
# 8. accumulate函数
## 8.1 accumulate函数前言
```
功能：（1）求和 （2）求连乘的结果  （3）string的合并

头文件： #include <numeric>

函数原型：

格式1： template<class InputIterator, class T>
        constexpr T accumulate(InputIterator first, InputIterator last, T init);                     # 计算给定初值init + 给定范围[first, last)中范围的和

格式2： template<class InputIterator, class T, class BinaryOP>
        constexpr T accumulate(InputIterator first, InputIterator last, T init, BinaryOP op);        # 利用二元函数op求和
```
## 8.2 accumulate函数的实例
```
vector<int> v {1, 2, 3, 4, 5};
int sum = accumulate(v.begin(), v.end(), 0);                              # 求数组的和    0（初值） + 1 + 2 + 3 + 4 + 5
int product = accumulate(v.begin(), v.end(), 1, std::multiplies<int>());  # 求数组的乘积  1 （初值）x 1 x 2 x 3 x 4 x 5
auto dash_fold = [](string a, int b) {
    return std::move(a) + '_' + std::to_string(b);
};
string s1 = accumulate(std::next(v.begin()), v.end(), to_string(v[0]), dash_fold);        # 用首元素开始 顺序构造 1-2-3-4-5
string s1 = accumulate(std::next(v.rbegin()), v.rend(), to_string(v.back()), dash_fold);  # 用尾元素开始 逆序构造 5-4-3-2-1
```
## 9. sort函数
```
sort(首元素地址, 尾元素地址);                      // 首元素地址, 尾元素地址必填 比较函数按照前面的区间进行递增排序
sort(首元素地址, 尾元素地址, 比较函数);           

（1） 简单数组排序
      int a[] = {9, 4, 2, 5, 6, -1};
      sort(a, a + 6);                             // 排序区间 a[0]---a[5]

（2） 简单数组降序排序
      static bool compare(int a, int b) 
      {
          return a > b;                           // a > b 则 a放在前面
      }
      int a[] = {9, 4, 2, 5, 6, -1};
      sort(a, a + 6, compare);                    // 排序区间 a[0]---a[5]

（3） 对结构体数组排序按照特定字段排序
      struct node {
          int x;
          int y;
      } ssd[10];
      static bool compare(node a, node b)
      {
          return a.x < b.x;                      // ssd结构体数组按照x升序排序
      }
      static bool compare1(node a, node b)
      {
          if (a.x != b.x) {
              return a.x < b.x;                  // 先按照x升序                  
          } else {
              return a.y > b.y;                  // 再按照y降序
          }
      }
      sort(ssd, ssd + 10, compare);              // 按照x升序排列
      sort(ssd, ssd + 10, compare1);             // 先按照x升序排列，再按照y降序排列

（4） 对容器进行排序（vector, string, dequeue）
      vector<int> v = {9, 4, 2, 5, 6, -1};
      sort(v.begin(), v.end());                  // 对容器v进行升序排列
      static bool cmp(int a, int b)
      {
         return a > b;                           // < 升序 > 降序
      }
      sort(v.begin(), v.end(), cmp);             // 对容器v进行降序排列

（5） 对二维的容器进行排序
      vector<vector<int>> nums{{1, 95}, {3, 80}, {2, 92}, {1, 90}, {3, 91}, {2, 97}};
      
方式1：
      sort(nums.begin(), nums.end());        // 只会对key进行升序 val是按照出现顺序排序
方式2：
      static bool cmp(vector<int>& a, vector<int>& b)
      {
          if (a[0] == b[0]) {
             return a[1] > b[1];            // 再按val降序
          } 
          return a[0] < b[0];               // 先按key升序
      }
      sort(nums.begin(), nums.end(), cmp);
方式3：
     sort(nums.begin(), nums.end(), [](vector<int>&a, vector<int>& b) {
          return a[0] == b[0] ? a[1] > b[1] : a[0] < b[0];                      
     });
```