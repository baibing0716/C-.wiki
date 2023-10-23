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
# 二、网络性能测试
## 1.1 网络IO性能测试-------环回网络IO性能测试
## 1.2 网络性能带宽、时延、数据包丢失iperf工具（必须掌握）
## 1.3 网络性能带宽、时延、数据包丢失netperf工具
