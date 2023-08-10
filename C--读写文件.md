# 一、Linux的inti文件
## 1.1 文件格式类型
```
[Unit]
Description=Read required files in advance
DefaultDependencies=false
Conflicts=shutdown.target
Before=shutdown.target
Requires=ureadahead-stop.timer
RequiresMountsFor=/var/lib/ureadahead
ConditionVirtualization=no

[Service]
ExecStart=/sbin/ureadahead -q
# when profiling, give it three minutes after sending SIGTERM to write out the pack file
TimeoutStopSec=3m

[Install]
WantedBy=default.target

[]    节section
k-v   键值对 通过等号表示
#     注释
```
# 二、CSV文件的读写

# 三、yaml文件的读写

# 四、Json文件读写

# 五、XML文件读写

# 六、protobuff的二进制文件读写 或者通用的二进制文件读写

# 七、普通的txt文件的读写