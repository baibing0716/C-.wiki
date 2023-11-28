# 一、io_uring库
## 1.1 io_uring库的作用
```
Linux Native 只能异步处理Direct IO

io_uring     能够处理异步处理所有IO模式，且支持轮询模式

io_uring核心：申请了一块环形数组的内存作为用户态、内核态的共享内存；这块环形数组的类型就是struct io_uring

io_uring三种工作模式： （1）中断驱动模式【default】         通过io_uring_enter()提交IO请求，然后检查CQ状态判断是否完成，

                                                          发送IO请求-------块设备处理中，其发送IO请求进程休眠-----IO请求处理完成，块设备发送硬中断通知进程

                      （2）轮询模式【poll模式】            需要文件系统、块设备支持，相比中断驱动模式，延迟更低，但会消耗更多CPU资源

                                                          发送IO请求-------块设备处理中，其发送IO请求进程轮询等待------块设备当前状态，块设备不需要发生硬中断

                      （3）内核轮询模式【提交sqpoll轮询模式】 创建内核线程执行SQ轮询 （分散读、聚集写 降低了系统调用次数）

                                                          n个进程发送n个IO请求------单独一个线程轮询监视该IO请求队列空满-------若在一定时间内IO请求队列为空，更新共享内存状态，内核陷入休眠，--------用户发送了IO请求唤醒poll进程-------队列不为空-----唤醒内核处理

异步读解耦： （1） 读请求下发    （2）读内容返回

解耦：   多个clientfd  ---------> 多个读请求-----------> submit queue
                                                                   \
                                                                     \
                                                                      内核
                                                                     /
                            用户去取数据<-------------complete queue /

存在问题：（1）多次拷贝的问题，如何解决？ ---------- mmap内存映射
          (2) 如何做到多线程的安全？    ---------- 环线队列解决  对请求和返回队列做成无锁环线队列保证了其多线程数据安全性
```
## 1.2 io_uring库的核心数据结构
```
// SQ 提交队列 SQE 提交队列中一项
// (1) 顶层结构 io_uring
struct io_uring {
    struct io_uring_sq sq;                
    struct io_uring_cq cq;
    unsigned flags;
    int ring_fd;

    unsigned features;
    int enter_ring_fd;
    __u8 int_flags;
    __u8 pad[3];
    unsigned pad2;
};

// (2) SQ
struct io_uring_sq {
    unsigned *khead;
    unsigned *ktail;
    // Deprecated: use `ring_mask` instead of `*kring_mask`
    unsigned *kring_mask;
    // Deprecated: use `ring_entries` instead of `*kring_entries`
    unsigned *kring_entries;
    unsigned *kflags;
    unsigned *kdropped;
    unsigned *array;
    struct io_uring_sqe *sqes;        // SQE的指针

    unsigned sqe_head;
    unsigned sqe_tail;

    size_t ring_sz;
    void *ring_ptr;

    unsigned ring_mask;
    unsigned ring_entries;

    unsigned pad[2];
};

// (3) CQ
struct io_uring_cq {
	unsigned *khead;
	unsigned *ktail;
	// Deprecated: use `ring_mask` instead of `*kring_mask`
	unsigned *kring_mask;
	// Deprecated: use `ring_entries` instead of `*kring_entries`
	unsigned *kring_entries;
	unsigned *kflags;
	unsigned *koverflow;
	struct io_uring_cqe *cqes;

	size_t ring_sz;
	void *ring_ptr;

	unsigned ring_mask;
	unsigned ring_entries;

	unsigned pad[2];
};
---------------------------------SQ Queue-------------------------------------
struct io_uring_sqe {
    __u8    opcode;		                        // 系统调用的IO操作码**********
    __u8    flags;		                        // SQ设定的flag如下
    __u16   ioprio;		                        // IO事件的优先级
    __s32   fd;		                            // 要读取事件的fd**********
    union {
        __u64	off;	// 针对fd的偏移量
        __u64	addr2;
        struct {
            __u32	cmd_op;
            __u32	__pad1;
        };
    };
    union {                                     // buffer的地址 如对于readv调用，创建一个iovec数组来读入数据，则addr就表示&iovec[0]**********
        __u64	addr;	
        __u64	splice_off_in;
    };
    __u32	len;	                            // buffer的长度**********
    union {
        __kernel_rwf_t	rw_flags;
        __u32		fsync_flags;
        __u16		poll_events;	/* compatibility */
        __u32		poll32_events;	/* word-reversed for BE */
        __u32		sync_range_flags;
        __u32		msg_flags;
        __u32		timeout_flags;
        __u32		accept_flags;
        __u32		cancel_flags;
        __u32		open_flags;
        __u32		statx_flags;
        __u32		fadvise_advice;
        __u32		splice_flags;
        __u32		rename_flags;
        __u32		unlink_flags;
        __u32		hardlink_flags;
        __u32		xattr_flags;
        __u32		msg_ring_flags;
        __u32		uring_cmd_flags;
    };
    __u64	user_data;	                        //  SQ完成时回传给用户的数据**********    
    union {                                     //  避免假的OIBS        
        __u16	buf_index;     // 指向固定buffer的index        
        __u16	buf_group;     // 用于分组缓冲区的选择
    } __attribute__((packed));    
    __u16	personality;                        // 如果使用的话 个性化数据
    union {
        __s32	splice_fd_in;
        __u32	file_index;
        struct {
            __u16	addr_len;
            __u16	__pad3[1];
        };
    };
    union {
        struct {
            __u64	addr3;
            __u64	__pad2[1];
        };        
        __u8	cmd[0];
    };
};


// (1) SQ中opcode字段
enum io_uring_op {
    IORING_OP_NOP,
    IORING_OP_READV,
    IORING_OP_WRITEV,
    IORING_OP_FSYNC,
    IORING_OP_READ_FIXED,
    IORING_OP_WRITE_FIXED,
    IORING_OP_POLL_ADD,
    IORING_OP_POLL_REMOVE,
    IORING_OP_SYNC_FILE_RANGE,
    IORING_OP_SENDMSG,
    IORING_OP_RECVMSG,
    IORING_OP_TIMEOUT,
    IORING_OP_TIMEOUT_REMOVE,
    IORING_OP_ACCEPT,
    IORING_OP_ASYNC_CANCEL,
    IORING_OP_LINK_TIMEOUT,
    IORING_OP_CONNECT,
    IORING_OP_FALLOCATE,
    IORING_OP_OPENAT,
    IORING_OP_CLOSE,
    IORING_OP_FILES_UPDATE,
    IORING_OP_STATX,
    IORING_OP_READ,
    IORING_OP_WRITE,
    IORING_OP_FADVISE,
    IORING_OP_MADVISE,
    IORING_OP_SEND,
    IORING_OP_RECV,
    IORING_OP_OPENAT2,
    IORING_OP_EPOLL_CTL,
    IORING_OP_SPLICE,
    IORING_OP_PROVIDE_BUFFERS,
    IORING_OP_REMOVE_BUFFERS,
    IORING_OP_TEE,
    IORING_OP_SHUTDOWN,
    IORING_OP_RENAMEAT,
    IORING_OP_UNLINKAT,
    IORING_OP_MKDIRAT,
    IORING_OP_SYMLINKAT,
    IORING_OP_LINKAT,
    IORING_OP_MSG_RING,
    IORING_OP_FSETXATTR,
    IORING_OP_SETXATTR,
    IORING_OP_FGETXATTR,
    IORING_OP_GETXATTR,
    IORING_OP_SOCKET,
    IORING_OP_URING_CMD,
    IORING_OP_SEND_ZC,
    IORING_OP_SENDMSG_ZC,

    /* this goes last, obviously */
    IORING_OP_LAST,
};
 
// SQ中flags字段 sq->flags = IOSQE_FIXED_FILE;
enum {
	IOSQE_FIXED_FILE_BIT,
	IOSQE_IO_DRAIN_BIT,
	IOSQE_IO_LINK_BIT,
	IOSQE_IO_HARDLINK_BIT,
	IOSQE_ASYNC_BIT,
	IOSQE_BUFFER_SELECT_BIT,
	IOSQE_CQE_SKIP_SUCCESS_BIT,
};

#define IOSQE_FIXED_FILE	    (1U << IOSQE_FIXED_FILE_BIT)                // 使用固定的文件集

#define IOSQE_IO_DRAIN		    (1U << IOSQE_IO_DRAIN_BIT)                  // （IO ）一次性发送SQ到kernel

#define IOSQE_IO_LINK		    (1U << IOSQE_IO_LINK_BIT)                   // 链接下一个SQ

#define IOSQE_IO_HARDLINK	    (1U << IOSQE_IO_HARDLINK_BIT)               // 强链接

#define IOSQE_ASYNC		        (1U << IOSQE_ASYNC_BIT)                     // 总是异步

#define IOSQE_BUFFER_SELECT	    (1U << IOSQE_BUFFER_SELECT_BIT)             // 从sqe->buf_group中选择缓冲区

#define IOSQE_CQE_SKIP_SUCCESS	(1U << IOSQE_CQE_SKIP_SUCCESS_BIT)          // 如果请求成功，则不发布CQE
---------------------------------CQ Queue-------------------------------------
struct io_uring_cqe {
	__u64	user_data;	// SQ中提交的用户数据的返回
	__s32	res;		// CQ中事件返回的结果
	__u32	flags;	    // flags设置如下
	__u64 big_cqe[];    // 针对ring为IORING_SETUP_CQE32（32位OS），此字段【16个字节】用来填充，使得CQ的大小扩大了1倍
};

cqe的flag设置如下

#define IORING_CQE_F_BUFFER         (1U << 0)              // 如果设置，高16位是缓冲区ID
#define IORING_CQE_F_MORE           (1U << 1)              // 如果设置，父SQE将生成更多CQE条目
#define IORING_CQE_F_SOCK_NONEMPTY  (1U << 2)              // 如果设置，则在套接字接收后读取更多数据
#define IORING_CQE_F_NOTIF          (1U << 3)              // 设置通知CQE。可用于区分他们来自发送。

struct io_sqring_offsets {                                 // SQ queue的偏移量
  uint32_t head;
  uint32_t tail;
  uint32_t ring_mask;
  uint32_t ring_entries;
  uint32_t flags;
  uint32_t dropped;
  uint32_t array;
  uint32_t resv1;
  uint64_t resv2;
};

struct io_cqring_offsets {                                // CQ queue的偏移量
  uint32_t head;
  uint32_t tail;
  uint32_t ring_mask;
  uint32_t ring_entries;
  uint32_t overflow;
  uint32_t cqes;
  uint64_t resv[2];
};

struct io_uring_params {                                  // io_uring_params
  uint32_t sq_entries;
  uint32_t cq_entries;
  uint32_t flags;
  uint32_t sq_thread_cpu;
  uint32_t sq_thread_idle;
  uint32_t features;
  uint32_t resv[4];
  struct io_sqring_offsets sq_off;
  struct io_cqring_offsets cq_off;
};
```
## 1.3 io_uring库的常用API
```
// io_uring本质上是替换了读、写接口，io_uring操作的对象是fd
------------------------------------------Construct-------------------------------------------
(1)  int io_uring_queue_init(unsigned entries, struct io_uring *ring, unsigned flags);       

     作用： 初始io_uring结构体 
     参数： entries 用户自定义
            flags通常置0 
     返回值： 成功0 失败 -1

(2)  // 通常是对struct iovec* iovecs结构体进行填充，存放用户态buffer和len
------------------------------------------Construct-------------------------------------------

(3)  struct io_uring_sqe* io_uring_get_sqe(struct io_uring *ring);
     作用： 获取SQ
     返回值：若为NULL，则continue，通常情况下该函数在一个循环中

(4)  void io_uring_prep_#OP函数 
     作用：填充SQ
     参数： 第一个参数都是SQ指针
     返回值： 此类函数的返回值均为void

     示例：       
     void io_uring_prep_writev(struct io_uring_sqe *sqe, int fd, const struct iovec *iovecs, unsigned nr_vecs, __u64 offset)

     void io_uring_prep_readv(struct io_uring_sqe *sqe, int fd, const struct iovec *iovecs, unsigned nr_vecs, __u64 offset)

(5)  void io_uring_sqe_set_data(struct io_uring_sqe *sqe, void *data);
     作用：填充SQ中user_data (可选)

     void* io_uring_cqe_get_data(const struct io_uring_cqe *cqe);
     作用：从CQ中带出来的user_data
     返回值： void*

(6)  int io_uring_submit(struct io_uring *ring);
     作用：把SQ队列中的内容下发给kernel

(7)  int io_uring_wait_cqe(struct io_uring *ring, struct io_uring_cqe** cqe_ptr)

     int io_uring_peek_cqe(struct io_uring *ring, struct io_uring_cqe **cqe_ptr)

     作用：用户态获取CQ io_uring_wait_cqe阻塞直至当前线程有一个CQE返回，io_uring_peek_cqe不会阻塞，若当前线程没有CQE，就返回错误

     返回值：成功0 失败 错误值
------------------------------------------Destroy-------------------------------------------
(8)  void io_uring_cqe_seen(struct io_uring *ring, struct io_uring_cqe *cqe)
     作用：对当前的CQE进行清除，避免用户态对CQ进行二次处理

(9)  void io_uring_queue_exit(struct io_uring *ring);
     作用：对io_uring进行销毁
```
## 1.4 io_uringd的执行流程
```
(1) 初始化io_uring_set------>创建SQ、CQ申请内存，更新SQ的tail

(2) io_uring_enter   -------->提交SQ队列----->kernel处理SQ队列------>完成的SQE加入到CQ中，更新CQ的tail

(3) io_uring_register-------->将注册文件或用户缓冲区，使内核能 长时间持有对该文件在内核内部的数据结构引用【内核和用户以注册文件或用户缓冲区**长期**通信】

io_uring 提供了一些用于特殊场景的高级特性：
File registration（文件注册）：每次发起一个指定文件描述的操 作，内核都需要 花费一些时钟周期（cycles） 将文件描述符映射到内部表示。对于那些 **针对同一文件进行重复操作**的场景，io_uring 支持 提前注册这些文件，后面直接查找就行了。


Buffer registration(缓冲区注册): 与file registration 类 似，direct I/O 场景中，内核需要 map/unmap memory areas。io_uring 支持提前注册这些缓冲区（buffers）

Poll ring（轮询环形缓冲区）：对于非常快是设备，处理中断的开 销是比较大的。io_uring 允许用户关闭中断，使用轮询模式。前面“三种工作模式”小节 也介绍到了这一点。

Linked operations（链接操作）：允许用户发送串联的请求。这两 个请求同时提交，但后面的会等前面的处理完才开始执行
```
# 二、 io_uring示例
# 2.1 使用 4 个 SQE，从输入文件中 读取最多 16KB 数据
```
#include "liburing.h"

#define QD    4 // io_uring 队列长度

int main(int argc, char *argv[]) {
    int i, fd, pending, done;
    void *buf;

    // 1. 初始化一个 io_uring 实例
    struct io_uring ring;
    ret = io_uring_queue_init(QD,    // 队列长度
                              &ring, // io_uring 实例
                              0);    // flags，0 表示默认配置，例如使用中断驱动模式

    // 2. 打开输入文件，注意这里指定了 O_DIRECT flag，内核轮询模式需要这个 flag，见前面介绍
    fd = open(argv[1], O_RDONLY | O_DIRECT);
    struct stat sb;
    fstat(fd, &sb); // 获取文件信息，例如文件长度，后面会用到

    // 3. 初始化 4 个读缓冲区
    ssize_t fsize = 0;             // 程序的最大读取长度
    struct iovec *iovecs = calloc(QD, sizeof(struct iovec));
    for (i = 0; i < QD; i++) {
        if (posix_memalign(&buf, 4096, 4096))
            return 1;
        iovecs[i].iov_base = buf;  // 起始地址
        iovecs[i].iov_len = 4096;  // 缓冲区大小
        fsize += 4096;
    }

    // 4. 依次准备 4 个 SQE 读请求，指定将随后读入的数据写入 iovecs 
    struct io_uring_sqe *sqe;
    offset = 0;
    i = 0;
    do {
        sqe = io_uring_get_sqe(&ring);  // 获取可用 SQE
        io_uring_prep_readv(sqe,        // 用这个 SQE 准备一个待提交的 read 操作
                            fd,         // 从 fd 打开的文件中读取数据
                            &iovecs[i], // iovec 地址，读到的数据写入 iovec 缓冲区
                            1,          // iovec 数量
                            offset);    // 读取操作的起始地址偏移量
        offset += iovecs[i].iov_len;    // 更新偏移量，下次使用
        i++;

        if (offset > sb.st_size)        // 如果超出了文件大小，停止准备后面的 SQE
            break;
    } while (1);

    // 5. 提交 SQE 读请求
    ret = io_uring_submit(&ring);       // 4 个 SQE 一次提交，返回提交成功的 SQE 数量
    if (ret < 0) {
        fprintf(stderr, "io_uring_submit: %s\n", strerror(-ret));
        return 1;
    } else if (ret != i) {
        fprintf(stderr, "io_uring_submit submitted less %d\n", ret);
        return 1;
    }

    // 6. 等待读请求完成（CQE）
    struct io_uring_cqe *cqe;
    done = 0;
    pending = ret;
    fsize = 0;
    for (i = 0; i < pending; i++) {
        io_uring_wait_cqe(&ring, &cqe);  // 等待系统返回一个读完成事件
        done++;

        if (cqe->res != 4096 && cqe->res + fsize != sb.st_size) {
            fprintf(stderr, "ret=%d, wanted 4096\n", cqe->res);
        }

        fsize += cqe->res;
        io_uring_cqe_seen(&ring, cqe);   // 更新 io_uring 实例的完成队列
    }

    // 7. 打印统计信息
    printf("Submitted=%d, completed=%d, bytes=%lu\n", pending, done, (unsigned long) fsize);

    // 8. 清理工作
    close(fd);
    io_uring_queue_exit(&ring);
    return 0;
}
```
## 2.2 复制文件
> io_uring 支持创建 I/O chain; 一个 chain 内的 I/O 是顺序执行的，多个 I/O chain 可以并行执行;
```
#include "liburing.h"

#define QD    64         // io_uring 队列长度
#define BS    (32*1024)

struct io_data {
    size_t offset;
    int index;
    struct iovec iov;
};

static int infd, outfd;
static unsigned inflight;

// 创建一个 read->write SQE chain
static void queue_rw_pair(struct io_uring *ring, off_t size, off_t offset) {
    struct io_uring_sqe *sqe;
    struct io_data *data;
    void *ptr;

    ptr = malloc(size + sizeof(*data));
    data = ptr + size;
    data->index = 0;
    data->offset = offset;
    data->iov.iov_base = ptr;
    data->iov.iov_len = size;

    sqe = io_uring_get_sqe(ring);                            // 获取可用 SQE
    io_uring_prep_readv(sqe, infd, &data->iov, 1, offset);   // 准备 read 请求
    sqe->flags |= IOSQE_IO_LINK;                             // 设置为 LINK 模式
    io_uring_sqe_set_data(sqe, data);                        // 设置 data

    sqe = io_uring_get_sqe(ring);                            // 获取另一个可用 SQE
    io_uring_prep_writev(sqe, outfd, &data->iov, 1, offset); // 准备 write 请求
    io_uring_sqe_set_data(sqe, data);                        // 设置 data
}

// 处理完成（completion）事件：释放 SQE 的内存缓冲区，通知内核已经消费了 CQE。
static int handle_cqe(struct io_uring *ring, struct io_uring_cqe *cqe) {
    struct io_data *data = io_uring_cqe_get_data(cqe);       // 获取 CQE
    data->index++;

    if (cqe->res < 0) {
        if (cqe->res == -ECANCELED) {
            queue_rw_pair(ring, BS, data->offset);
            inflight += 2;
        } else {
            printf("cqe error: %s\n", strerror(cqe->res));
            ret = 1;
        }
    }

    if (data->index == 2) {        // read->write chain 完成，释放缓冲区内存
        void *ptr = (void *) data - data->iov.iov_len;
        free(ptr);
    }

    io_uring_cqe_seen(ring, cqe);  // 通知内核已经消费了 CQE 事件
    return ret;
}

static int copy_file(struct io_uring *ring, off_t insize) {
    struct io_uring_cqe *cqe;
    size_t this_size;
    off_t offset;

    offset = 0;
    while (insize) {                      // 数据还没处理完
        int has_inflight = inflight;      // 当前正在进行中的 SQE 数量
        int depth;  // SQE 阈值，当前进行中的 SQE 数量（inflight）超过这个值之后，需要阻塞等待 CQE 完成

        while (insize && inflight < QD) { // 数据还没处理完，io_uring 队列也还没用完
            this_size = BS;
            if (this_size > insize)       // 最后一段数据不足 BS 大小
                this_size = insize;

            queue_rw_pair(ring, this_size, offset); // 创建一个 read->write chain，占用两个 SQE
            offset += this_size;
            insize -= this_size;
            inflight += 2;                // 正在进行中的 SQE 数量 +2
        }

        if (has_inflight != inflight)     // 如果有新创建的 SQE，
            io_uring_submit(ring);        // 就提交给内核

        if (insize)                       // 如果还有 data 等待处理，
            depth = QD;                   // 阈值设置 SQ 的队列长度，即 SQ 队列用完才开始阻塞等待 CQE；
        else                              // data 处理已经全部提交，
            depth = 1;                    // 阈值设置为 1，即只要还有 SQE 未完成，就阻塞等待 CQE

        // 下面这个 while 只有 SQ 队列用完或 data 全部提交之后才会执行到
        while (inflight >= depth) {       // 如果所有 SQE 都已经用完，或者所有 data read->write 请求都已经提交
            io_uring_wait_cqe(ring, &cqe);// 等待内核 completion 事件
            handle_cqe(ring, cqe);        // 处理 completion 事件：释放 SQE 内存缓冲区，通知内核 CQE 已消费
            inflight--;                   // 正在进行中的 SQE 数量 -1
        }
    }

    return 0;
}

static int setup_context(unsigned entries, struct io_uring *ring) {
    io_uring_queue_init(entries, ring, 0);
    return 0;
}

static int get_file_size(int fd, off_t *size) {
    struct stat st;

    if (fstat(fd, &st) < 0)
        return -1;
    if (S_ISREG(st.st_mode)) {
        *size = st.st_size;
        return 0;
    } else if (S_ISBLK(st.st_mode)) {
        unsigned long long bytes;

        if (ioctl(fd, BLKGETSIZE64, &bytes) != 0)
            return -1;

        *size = bytes;
        return 0;
    }

    return -1;
}

int main(int argc, char *argv[]) {
    struct io_uring ring;
    off_t insize;
    int ret;

    infd = open(argv[1], O_RDONLY);
    outfd = open(argv[2], O_WRONLY | O_CREAT | O_TRUNC, 0644);

    if (setup_context(QD, &ring))
        return 1;
    if (get_file_size(infd, &insize))
        return 1;

    ret = copy_file(&ring, insize);

    close(infd);
    close(outfd);
    io_uring_queue_exit(&ring);
    return ret;
}
```