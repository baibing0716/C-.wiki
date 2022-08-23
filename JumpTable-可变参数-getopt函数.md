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

//通过opt_fun[index]调用不同的函数，减少了switch case或者 if else分支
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
