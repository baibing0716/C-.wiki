# 一、文件IO性能测试---指标IOPS（Input/Output per second）
## 1.1 Linux自带的工具dd
```
dd工具：通过复制同一个文件（相同的数据量）所需的时间长短粗略评估磁盘IO性能
```
## 1.2 参数说明
```
bs=BYTES             字节读写一次最多字节（默认值：512）,覆盖ibs和obs

cbs=BYTES            BYTES一次转换字节

conv=CONVS           CONVS根据逗号分隔的符号列表转换文件

count=N              N只复制N个输入块

ibs=BYTES            一次最多读取字节（默认值：512）（单次输入字节数）

if=FILE              从FILE读取而不是从stdin读取的FILE(输入)

iflag=FLAGS          按照逗号分隔的符号列表读取的标志（输入分隔符）

obs=BYTES            BYTES一次写入BYTES字节（默认值：512）

of=FILE              FILE写入FILE而不是stdout

oflag=FLAGS          标志按照逗号分隔的符号列表写入

seek=N               N跳过输出开始时的N个obs大小的块

skip=N               N跳过输入开始时N个ibs大小的块

status=Level         级别要打印到stderr的信息级别； (1)“none”隐藏除错误消息外的所有内容 (2)'noxfer'抑制最终传输统计信息 (3) “progress”显示定期传输统计信息
```
<hr/>

```
格式转换说明：
  block     pad newline-terminated records with spaces to cbs-size
  unblock   replace trailing spaces in cbs-size records with newline
  lcase     change upper case to lower case
  ucase     change lower case to upper case
  sparse    try to seek rather than write the output for NUL input blocks
  swab      swap every pair of input bytes
  sync      pad every input block with NULs to ibs-size; when used
            with block or unblock, pad with spaces rather than NULs
  excl      fail if the output file already exists
  nocreat   do not create the output file
  notrunc   do not truncate the output file
  noerror   continue after read errors
  fdatasync  physically write output file data before finishing
  fsync     likewise, but also write metadata
```
<hr/>

```
FlAG设定的值：

  append    append mode (makes sense only for output; conv=notrunc suggested)
  direct    use direct I/O for data
  directory  fail unless a directory
  dsync     use synchronized I/O for data
  sync      likewise, but also for metadata
  fullblock  accumulate full blocks of input (iflag only)
  nonblock  use non-blocking I/O
  noatime   do not update access time
  nocache   Request to drop cache.  See also oflag=sync
  noctty    do not assign controlling terminal from file
  nofollow  do not follow symlinks
  count_bytes  treat 'count=N' as a byte count (iflag only)
  skip_bytes  treat 'skip=N' as a byte count (iflag only)
  seek_bytes  treat 'seek=N' as a byte count (oflag only)
```
### 1.1.3 使用实例
```
dd if=/dev/zero of=dd1.dat conv=fsync oflag=direct bs=1K count=100K

dd if=/dev/zero of=dd1.dat conv=fsync oflag=direct bs=8K count=100K

dd if=/dev/zero of=dd1.dat conv=fsync oflag=direct bs=1M count=10K

dd if=/dev/zero of=dd1.dat conv=fsync oflag=direct bs=8M count=2K
```
## 1.2 fio工具（必须掌握）
### 1.2.1 fio工具的作用
```
fio工具用来测试磁盘IO、网络IO的IOPS（Input/Output Per Second）

网络IO、磁盘IO性能参数：（1） IOPS  （2）带宽  （3）响应时间   （4）磁盘繁忙程度、队列深度、每秒队列满的次数等

fio支持的13种不同的IO引擎： libaio、liburing、sync、mmap、PosixAIO、splic、network等
```
### 1.2.2 参数说明
![fio参数说明](https://img2020.cnblogs.com/blog/1802021/202105/1802021-20210512134435190-1160272376.png)
### 1.2.3 fio示例
```
顺序读
fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=read --runtime=100 

--name=自定义  --filename=测试盘的目录 -randrepeat=1 --direct=1绕过机器buff测试结果更真实 --iodepth=1 IO队列深度 fio总并发数 = iodepth * numjobs;

--ioengine=测试时使用的IO引擎 --bs=单次IO块文件大小 --size=本次测试文件的大小 --numjobs=测试线程数  --rw=读写方式 --runtime=测试时间为100s

顺序写

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=write --runtime=100 

随机读

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=randread --runtime=100 

随机写

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=randwrite --runtime=100 


随机读写混合

fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=randrw --rwmixread=75 --runtime=100 

解释： --rwmixread=75  在混合读写模式下，read占75%   随机性体现在 --rw=randrw
       --rwmixwrite=30 在混合读写模式下，write占30%  随机性体现在 --rw=randrw

顺序读写混合
fio --name=test1 --filename=/dev/sda1 --randrepeat=1 --direct=1 --iodepth=1 --ioengine=psync --bs=4k --size=2G --numjobs=10 --rw=rw --rwmixread=75 --runtime=100 
```
## 1.3 Linux操作系统之文件系统IO性能测试iozone
### 1.3.1 iozone工具简介
```
iozone工具主要作用： 测试OS的filesystem的测试工具------>（文件系统）

测试范围： write , Repeated-write, Read, Repeated-Read, Random Read, Random Write, Random Mix, Backwards Read, Record Rewrite, Strided Read, Fwrite, Frewrite, Fread, Freread, Mmap, Async I/O;

测试场景：单机、多机并发、多线程、多CPU（指定CPU缓存大小）、同步IO、异步IO读写都支持
```
### 1.3.2 iozone参数（待补充）
```
```
### 1.3.3 iozone示例
```
例：iozone -a -n 512m -g 4g -i 0 -i 1 -i 5 -f /mnt/iozone  -c -C -+k -+n  -e -Rb ./iozone.xls

进行全面测试.最小测试文件为512M直到测试到4G.测试read,write,和Strided Read.测试的地方在mnt下。生成Excel的文件; 要验证正确性可以加 -+d
```
# 二、网络性能测试
## 2.1 网络IO性能测试-------环回网络IO性能测试
## 2.2 网络性能带宽、时延、数据包丢失iperf工具（必须掌握）
### 2.2.1 iperf工具功能
```
网络性能： (1) 带宽  (2) 延迟抖动  （3）数据包丢失情况     [针对TCP、UDP协议]

iperf就是网络性能测试工具
```
### 2.2.2 iperf参数说明
```
--------------------------------------------必须参数-------------------------------------------------------
-s    以server模式启动                                       iperf -s

-c    以client模式启动                                       iperf -c 222.32.11.23

--------------------------------------------通用参数-------------------------------------------------------
-f    以[k|m|K|M]显示报告(Kbits|Mbits|KBytes|MBytes)         iperf -c 222.32.11.23 -f K       -f 指定显示单位

-i    以秒为单位间隔显示报告                                  iperf -c 222.32.11.23 -i 2       -i 指定刷新时间间隔

-l    设定缓存区大小（单位KB）                                iperf -c 222.32.11.23 -l 16      -l 指定缓冲区大小                               

-o    设定报告和错误信息输出的文件                            iperf -c 222.32.11.23 -o D:\iperflog.txt -o 指定输出文件位置

-p    指定server、client的端口                               iperf -s p 9999 -c 222.32.11.23 -p 9999 

-u    设定使用协议为UDP协议

-w    指定TCP协议的窗口大小

-M    指定TCP协议的最大MTU值   

-m    显示TCP协议的最大MTU值   

-N    设定TCP不延时
--------------------------------------------Server专用参数-------------------------------------------------------
-D    以服务的方式运行iperf         iperf -s -D

-R    停止iperf服务，针对-D         iperf -s -R
--------------------------------------------Client专用参数-------------------------------------------------------
-d    同时进行双向传输测试

-n    指定传输的字节数              iperf -c 1.1.1.1 -n 1000000

-r    单独进行双向传输测试

-t    测试时间（默认10s）           iperf -c 1.1.1.1 -t 5

-F    指定需要传输的文件

-T    指定TTL值
```
### 2.2.3
## 2.3 网络性能带宽、时延、数据包丢失netperf工具
# 3. 磁盘性能测试工具
```
(1) iostat

(2) fio工具                              # fio工具也可以测试磁盘性能

(3) hdparam -tT  /dev/sda                # 粗略评估磁盘性能
```