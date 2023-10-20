# 一、io_uring库
## 1.1 io_uring库的作用
```
Linux Native 只能异步处理Direct IO

io_uring     能够处理异步处理所有IO模式，且支持轮询模式

io_uring核心：申请了一块环形数组的内存作为用户态、内核态的共享内存；这块环形数组的类型就是struct io_uring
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

(3) io_uring_register-------->将
```
# 二、 io_uring性能测试