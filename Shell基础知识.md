# 一、 Shell的基础知识
https://blog.csdn.net/qq_51625703/article/details/124430435 <br/>
https://blog.csdn.net/w918589859/article/details/108752592 <br/>
https://www.cnblogs.com/blknemo/p/10039997.html<br/>
## 1.1  Shell的理解
```
Shell脚本语言的作用：批处理

Shell解释器：按行去解释.sh结尾的脚本语言（逐行读取）

Shell的执行：从终端fork一个进程利用exec族函数去执行脚本

Shell的快捷键： 
     (1) 光标定位
            ctrl + A         定位到光标首部
            ctrl + E         定位到光标尾部
     (2) 剪切删除【UK英国】及 粘贴
            ctrl + U         首部---->光标位置 全部删除或剪切
            ctrl + K         光标位置---->尾部 全部删除或剪切
            ctrl + Y         粘贴
     (3) 暂停、恢复屏幕输出
            ctrl + S         暂停屏幕输出
            ctrl + Q         恢复屏幕输出
    （4）清屏、退出终端
            ctrl + L         清屏
            ctrl + D         退出终端

    （5）强制终止当前进程、命令
            ctrl + C         强制终止当前命令
            ctrl + Z         强制终止当前命令
```
## 1.2 输入输出的重定向
```
（1）Linux默认的输入输出文件设备
         设备     设备名     文件描述符      类型
         keyboard dev/stdin     0          stdin
         monitor  dev/stdout    1          stdout
         monitor  dev/stderr    2          stderr

(2) Linux的输入重定向 即 重新指定Linux的输入文件 （把文件中内容读取到cmd中）
         cmd < file                            cmd把file的内容作为标准输入
         cmd << "symbol"                       cmd把stdin中读入的内容作为输入 内容会被“标识符symbol”截断
         cmd < file_input > file_output        cmd把file_input中的内容作为输入 把file_output作为输出

(3) Linux的输出重定向 即 重新指定Linux的输出文件（把cmd的内容写入文件中）
         cmd > file                            cover        把cmd结果写入file中
         cmd >> file                           append       把cmd结果写入file中

(4) Linux的标准错误的重定向 即重新指定Linux的错误输出（把cmd的错误内容写入文件）
         cmd 2> file                           cover        把cmd错误结果写入file中
         cmd 2>> file                          append       把cmd错误结果写入file中
----------------------------------------------------------------------------------------
拓展：将cmd的正确输出、错误输出一起重定向到file中（两种格式）
(a)以覆盖、追加的方式 将cmd的正确输出、错误输出一起重定向到file中
         cmd > file  2>&1
         cmd >> file 2>&1
(b)同上
         cmd &>  file         # 推荐使用 
         cmd &>> file         # 推荐使用
----------------------------------------------------------------------------------------
(5) 多条cmd执行顺序
         cmd1; cmd2; cmd3                      cmd1 cmd2 cmd3 逐条执行 命令之间无逻辑关系
         cmd1 && cmd2                          cmd1 执行成功 cmd2 才会执行  cmd1 执行失败  cmd2则不会执行（后者对前者有依赖关系）
         cmd1 || cmd2                          cmd1 执行成功 cmd2 不会执行  cmd1 执行失败  cmd2则会执行  （后者对前者有依赖关系）
```
## 1.3 命令别名查看
## 1.4 shell的输入、输出
```
--------------------------------------输入----------------------------------------
read [选项][变量名]
选项:
    -a  后跟一个变量，该变量会被认为是个数组，然后给其赋值，默认是以空格为分割符。
    -p： “提示信息”：在等待read输入时，输出提示信息
    -t： 秒数：read命令会一直等待用户输入，使用此选项可以指定等待时间
    -n： 数字：read命令只接受指定的字符数，就会执行
    -s： 隐藏输入的数据，适用于机密信息的输入
    -d： 后面跟一个标志符，其实只有其后的第一个字符有用，作为结束的标志。
    -e： 在输入的时候可以使用命令补全功能。
变量名:
       变量名可以自定义，如果不指定变量名，会把输入保存入默认变量REPLY.
       如果只提供了一个变量名，则整个输入行赋予该变量.
       如果提供了一个以上的变量名，则输入行分为若干字，一个接一个地赋予各个变量，而命令行上的最后一个变量取得剩余的所有字
#（1）提示“请输入姓名”并等待30 秒，把用户的输入保存入变量name 中，看看变量“$name”中是否保存了你的输入
read -t 30 -p "Please input your name: " name
echo "Name is $name" 

#（2） 提示“请输入年龄”并等待30秒，把用户的输入保存入变量age中，年龄是隐私，所以我们用“-s”选项隐藏输入
read -s -t 30 -p "Please enter your age: " age
echo -e "\n"                                    
echo "Age is $age"
#（3） 提示“请选择性别”并等待30秒，把用户的输入保存入变量gender 使用“-n1”选项只接收一个输入字符就会执行（都不用输入回车）
read -n 1 -t 30 -p "Please select your gender[M/F]:" gender               
echo -e "\n"
echo "Sex is $gender"
--------------------------------------输入----------------------------------------
--------------------------------------输出----------------------------------------
--------------------------------------输出----------------------------------------
```
# 二、 Shell的变量
## 2.1  Shell变量的分类
```
1. 用户自定义的变量： 变量名、变量的值、变量作用（全部自定义）

2. 环境变量（全部大写） /etc/profile 变量名 确定 变量值（可修改） 变量作用 不可修改

3. bash中预定义变量   变量名 确定 变量值 可修改 变量作用 可修改

4. 位置参数变量       变量名 确定 变量值 可修改 变量作用 可修改
```
<hr/>

## 2.2  Shell脚本编程中的特殊符号
```
     符号          作用：
     单引号''      单引号里面解析：原始字面量的解析字符串 
     双引号""      双引号里面解析：对$ "`" "\"会特殊对待，$: 调用变量的值 `: 引用命令 \: 转义字符
     反引号``      不推荐使用 推荐使用括号去call cmd 即$(cmd)
     
     $()           调用系统命令
     ()            圆括号中可以放多条的命令
     {}            大括号中也可以放多条的命令 但是通过${变量名}可以解析变量--->从而对变量修改
     []            条件判断
     $变量名       仅仅获取变量的值
```
## 2.3 Shell的自定义变量
```
(1) 自定义变量定义的时候必须被初始化
    name="shen chao"
    2name="shen chao"        # 变量名不能以数字开头
    name = "shen chao"       # "="左右两边不能有空格
    name=shen chao           # 变量中间如有空格 必须用 ""包含变量的值

(2) 自定义变量的调用
    $变量名                  # 方式1
    ${变量名}                # 方式2 推荐

(3) 变量的查看 变量的删除

    set命令                  # 查看OS所有的变量（用户自定义变量 + 系统环境变量）
    set -u                   # 启用该选项 调用未设定变量会报错(OS默认调用未设定变量不会报错) set +u  禁用该选项
    set -x                   # 启用该选项 调用命令之前先输出命令然后再执行                  set +x  禁用该选项
    unset 变量名             # 删除自定义变量名
```
<hr/>

## 2.4 环境变量
```
(1) 环境变量的定义
    export 变量名=“变量值”

(2) 环境变量的查看 
    env                      # 只能查看系统的环境变量，不能查看用户自定义的变量
    env | grep "pattern"     # 查看某种筛选条件的环境变量

(3) 删除环境变量
    unset 变量名              # 删除自定义变量和系统环境变量是一个cmd
```
<hr/>

## 2.5 执行脚本时获取用户输入参数 类似 int argc 和 char** argv
```
    $#           参数个数
    $n           $0 脚本名称    第一个参数 ${1}  ...
    $*           所有参数看成一个整体即char** argv数组，代表所有的参数
    $@           所有参数分开对待，                    代表所有的参数  
```

## 2.6 预定义的变量（获取进程的执行状态、PID、后台最后一个进程PID）
```
    $?           进程执行返回状态
    $$           PID
    $!           后台最后一个进程PID
```
# 三、 运算符
## 3.1 算数运算符 
```
+ - * / %五种运算
(1) val = `expr 2 + 2`        # 表达式之间必须要有空格 2+2是不可以的 

(2) val = `expr 2 - 2` 

(3) val = `expr 2 \* 2`       # expr中的*必须经过转义

(4) val = `expr 2 / 2` 

(5) val = `expr 2 % 2` 
```
<hr/>

## 3.2 关系运算符(= != > < >= <=) 用选项的方式表示
```
-eq            equal                    [ $a -eq $b ]
-nq            not equal                [ $a -nq $b ]
-gt            greater than             [ $a -gt $b ] 
-lt            less than                [ $a -lt $b ]
-ge            greater equal            [ $a -ge $b ]
-le            less equal               [ $a -lq $b ]
```
## 3.3 逻辑运算符
```
!          非                           [!false]  返回true
-a         与 and                       [ $a -lt 20 -a $b -gt 100 ] 返回true 或 false 
-o         或 or                        [ $a -lt 20 -a $b -gt 100 ] 返回true 或 false
```
<hr/>

## 3.4 字符串运算符
```
==                  检查字符串相等
!=                  检查两个字符串是否相等
-z       zero       检查字符串len = 0, 则返回true
-n       not zero   检查字符长度len != 0, 则返回true
str                 检查字符串是否为empty, 如果为空，返回true

思考字符串粘贴：
${name}456          在变量后面concat “456”
```
## 3.5 文件测试运算符（重点）
```
（1） 检查文件类型
-b           block file 
-c           character file
-d           directory file
-f           普通file
-p           pipe file

 (2) 检查文件执行权限
-r        
-w
-x

 (3) 检查文件是否存在
-e         exist         # 判断文件、目录是否存在

 (4) 检查文件是否为空
-s         stat          # 检查文件是否为空  

 (5) 检查文件UID GID
-u         UID           # 检查文件是否设置了UID
-g         GID           # 检查文件是否设置了GID
```
## 3.6 文件之间比较
```
file1 -nt file2          # 文件1的修改时间 > 文件修改时间 即file1比较新 返回true new than
file1 -ot file2          # 文件1的修改时间 < 文件修改时间 即file2比较新 返回true old than
file1 -ef file2          # 文件1的inode == 文件2的inode  及file1、file2为同一个文件
```
# 四、流程控制语句
## 4.1 if 条件判断
```
（1） 单分支if条件判断
       if [ 条件判断表达式 ]; then
           程序 
       fi

(2)  双分支if条件判断
       if [ 条件判断表达式 ]; then
           do sth1
       else
           do sth2
       fi

(3)  多分支if条件判断
       if [ 条件判断表达式 ]; then
           do sth1
       elif [ 条件判断表达式 ]; then
           do sth2
       elif [ 条件判断表达式 ]; then
           do sth3
       else
           do sth
       fi
```
<hr/>

## 4.2 多分支case语句
```
case $变量名 in
    "值1")
        程序
        ;;
    "值2")
        程序
        ;;
    "值3")
        程序
        ;;
    *)                          # 默认程序
        程序
        ;;
esac                            # 结束
```
<hr/>

```
read -p "pls input a character, and Press "Enter" to confirm: " KEY
case "$KEY" in
  [a-z]|[A-z])                                   # 中间加不加 | 都可以 
      echo "this is a letter."
      ;;
  [0-9])
      echo "this is a number."
      ;;
  *)
      echo "this is other character."
      ;;
esac
```

## 4.3 循环语句
```
(1) for循环的两种格式
    for 变量 in 值1 值2 值3...（也可以是一个文件等） 
       do
          do sth
       done
    for ((初始值; 循环控制条件; 变量变化))
       do
          do sth
       done
(2) while循环
    while [ 条件表达式 ]
       do
          do sth
       done
(3) util循环 不成立则进入循环 成立退出循环
    util [ 条件表达式 ]
       do
          do sth
       done
```
<hr/>

```
(1) for 循环的实例两种格式 
for time in morning noon afternoon night
    do
        echo "This time is $time"
    done

输出结果：
This time is morning
This time is noon
This time is afternoon
This time is night
--------------------------------------------------------------------------
function sum()
{
    total=0
    for((i=0; i<=$num; i++))
        do
            total=$(($total+$i))
        done
    echo "The sum of 1 + 2 + 3 ... + $1 is $total"
}

read -p "pls input a number: " -t 30 num                   # 用户输入参数 -p 提示语句 -t 超时时间  num接收用户的输入参数的变量

y=$(echo $num|sed 's/[0-9]//g')

if [ -z "$y"]                                              # 判断变量y是否为空，以确定变量num是否为数字
    then
        sum $num                                           # 调用sum函数，并把变量num的值作为第一个的参数传递给sum函数
else
    echo "Error!! Pls input a number!"
fi

输出结果：
pls input a number: 100
The sum of 1 + 2 + 3 ... + 100 is 5050

(2) while循环实例
price=$(expr $RANDOM % 100)
times=0
echo "price[0-100], guess:\n"
while true
  do
    let times++
    read -p "pls input price: " inPrice
    if [ $inPrice -eq $price ]; then
        echo "this is right, actually The price is $inPrice"
        echo "u guess $times times"
        exit 0
    elif [ $inPrice -gt $price ]; then
        echo "too high"
    else
        echo "too low"
    fi
  done

(3) until 循环实例
i=0
until [ $i -gt 30 ]                # 当条件满足的时候退出循环
  do
    sum=$(($sum + $i))
    let i++                        # 自变量自增  另一种写法 i=$(($i + 1))
  done
echo "result sum = $sum"
输出结果：
   result sum = 465
```
# 四、函数
```
function 函数名() {

}
```