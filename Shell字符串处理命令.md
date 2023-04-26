# 一、正则表达式
```
（1）目的：对文本（字符串）进行过滤、替换（编辑）、格式化等  regular expression

 (2) 正则表达式： pattern = 特殊字符 + 文本字符 

 (3) 正则表达式分类： Basic RE    Extend RE
```
<hr/>

```
(1) 匹配字符的（单个字符、字符集合、字符范围、字符间的选择）

(2) 匹配次数

(3) 位置锚定

位置锚定： 
          ^           用于pattern的最左侧，以pattern开头的行
          $           用于pattern的最右侧，以pattern结尾的行
          ^$          组合符 表示空行

匹配字符：
         [abcd]       匹配[]内任意一个字符等价于===[a-d]
         [^abcd]      ^在[]内表示取反，匹配除了[]内的所有字符
         .            通配符 匹配除换行符 \n 之外的任何单字符
         *            通配符所有内容
         .*           组合符 匹配所有内容
         ^.*          组合符 匹配以任意多个字符开头的内容
         .*$          组合符 匹配以任意多个字符结尾的内容

匹配次数：
        {n}           匹配出现n次
        {n,}          至少匹配出现n次
        {n, m}        在[n,m]区间次
        +             >= 1次 等价于 {1,}
        ？            <= 1次 等价于 {0, 1}

示例：
     ^[0-9a-z_-]+{3,15}abc$

## ^为匹配输入字符串的开始位置

## 0-9 a-z _-组合的字符串长度必须在3-15这个区间

## abc$匹配字母 abc 并以 abc 结尾，$ 为匹配输入字符串的结束位置。
```
# 二、文本处理命令
## 1. cut命令-----针对文件或管道----按行处理
```
测试文本 cut.txt
a_202204110214_10.251.82.225
b_202204110215_10.251.82.223
b_202204110212_10.251.82.226
c_202204110214_10.251.82.228

# 截取第一个字符 第三个字符 a2 b2 b2 c2
cut -b 1,3 cut.txt        ## 1,3 表示的是第一个字符、第三个字符 【-b 以字节为单位截取】

# 截取3-6这段字符串 2022 2022 2022 2022
cut -b 3-6 cut.txt  

#

```
## 2. sort命令

## 3. uniq去重命令(只能去除相邻的重复行)
```
# 测试文本 uniq.txt
dong dong
lai lai
dong dong
shun shun
shun shun
fan fan
fan fan
dian dian


(1) uniq -u uniq.txt            # 只显示出现一次的行
输出结果：
dong dong                   # 不相邻的重复的行 认为是两行
lai lai
dong dong
dian dian

(2)uniq -d uniq.txt            # 只显示(相邻)重复的行
输出结果：
shun shun
fan fan

(3)uniq -c uniq.txt           # 删除文件中相邻的重复的行 And 显示每行出现的次数
输出结果：
1 dong dong
1 lai lai
1 dong dong
2 shun shun
2 fan fan
1 dian dian

(4)uniq uniq.txt             # 不加参数的选项后的输出
dong dong
lai lai
dong dong
shun shun
fan fan
dian dian
```
<hr/>

## 4. wc统计命令
```
wc 统计文件的行数、字节数、单词数
#测试文本 wc.txt
dong dong
lai lai
shun shun
fan fan
dian dian

#不加参数选项
(1) wc wc.txt
 5 10 46 cut2.txt           # 行数 字数 字节数 文件名

(2) wc -l wc.txt
 5 wc.txt                  # -l 行数

(3) wc -w wc.txt
 10 wc.txt                 # -w 字数

(4) wc -c wc.txt
 46 wc.txt                 # -c 字节数    
```
<hr/>

## 6. 文本处理三剑客grep sed awk
### 6.1 文本过滤 grep
```
grep本身是按行输出

格式： 
     grep [选项] [pattern] file

选项：
     -E   支持扩展正则

匹配控制选项：
     -i   忽略大小写
     -v   反转匹配的pattern

输出选项
     -o   只输出查找pattern
     -n   输出行号
     -c   打印匹配的行数
     -l   输出匹配的每一行
```
### 6.2 文本编辑 sed
```
sed stream editor  对文本进行增删改查（过滤字符串 取出指定行）

sed的工作原理： 从文件中按行读取以后 加载到sed的模式空间 看是否符合pattern 
               不符合pattern则不输出到屏幕 符合pattern,处理然后输出屏幕
               源文件单行--->sed模式空间--->pattern--->结果是否符合预期
sed格式：
            sed [选项]  [sed内置命令字符] [输入文件]
选项：
            -n    通常与sed内置p结合使用 不匹配的不输出了
            -i    修改的结果写入src文件, 如果不加-i修改的是sed本身的缓存
            -e    多次编辑，不需要管道符了
            -r    支持RE

sed内置命令：
            a     append在指定行后追加
            d     delete删除指定行
            i     insert在指定行插入一行或多行文本
            p     print查看指定行
            s/pattern/替换内容/g 匹配pattern然后全局替换为想要替换的内容

sed的匹配范围:
           空地址         全文处理
           单地址         指定文件某一行
           /pattern/     符合pattern的每一行  /pattern1/, /pattern2/ 可以串联
           范围区间       10,20 表示10到20行 10,+5 表示10到15行
           指定搜索步长    1~2 表示从第1行开始 步长为2的行 如 1 3 5 7 9 2~2 表示从第2行开始，步长为2的行 如 2 4 6 8 10
```
<hr/>

```
# 测试文本 luffcity.txt
My name is change.
I teach Linux.
I Like play computer game.
My website is http://www.pythondoc.com.cn.
My sister is reading high school.

// sed查看
sed -n "2,4p" luffcity.txt            ## 查看2-4行的文本
sed -n "2p"   luffcity.txt            ## 只查看第2行的文本

// sed查看 匹配/pattern/的行内容
sed -n "/linux/p" luffcity.txt         

// sed 删除 包含game的行
sed -n "/game/d" luffcity.txt         ## 只是删除了sed缓冲区的内容，并未对源文件进行修改
sed -n -i "/game/d" luffcity.txt      ## 必须加 -i 如果想对源文件修改必须加该选项
sed -n -i "5,$d" luffcity.txt         ## 把源文件从第5行开始到$(表示最后一行) d(sed内置命令) 全部删除
```
```
// sed 替换 模式
sed "s/你想找的内容/你想替换的内容/g"    全部替换  sed "s/pattern/替换内容/g"
sed "s#你想找的内容#你想替换的内容#g"    同上      (1)sed "s###"  (2)sed "s@@@"  (3) sed "s///"都可以
sed "s@你想找的内容@你想替换的内容@g"    同上 

sed "行范围s/旧串/新串/g"               局部替换 按照行范围

// sed 替换源文件My 为 I
sed -i "s/My/I/g" luffcity.txt          # -i 修改源文件  s///替换模式

// sed 多次编辑一个文件 把My换为I 把Linux替换Windows
sed -i -e "s/My/I/g" -e "/s/Linux/Windows/g" luffcity.txt

// sed 插入和追加 行
sed -i "2a This is new add line1" luffcity.txt      ## 在第2行后追加（新行为第3行）
sed -i "4i This is new add line2" luffcity.txt      ## 在第4行前追加（新行为第4行）
sed -i "2a Hello world\n Welcome here!"             ## 在第2行追加2行 

// sed 空地址 表示全范围
sed -i "a --------" luffcity.txt                    ## 在sed内置命令a后空格 表示空地址 在每一行后面都添加分隔符 --------
### 6.3 文本格式化 awk
```
```