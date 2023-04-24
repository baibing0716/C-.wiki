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
```