## 1. 查看磁盘
```bash
[root@iz2ze148jq0xn06jls2jw3z ~]# fdisk -l

Disk /dev/vda: 42.9 GB, 42949672960 bytes, 83886080 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x0008d73a

   Device Boot      Start         End      Blocks   Id  System
/dev/vda1   *        2048    83884031    41940992   83  Linux

Disk /dev/vdb: 536.9 GB, 536870912000 bytes, 1048576000 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```
可以看到，服务器有两个磁盘：
- 系统盘：/dev/vda
- 数据盘：/dev/vdb

## 2. 查看磁盘使用情况
```bash
[root@iz2ze148jq0xn06jls2jw3z ~]# df -lh
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda1        40G  1.4G   36G   4% /
devtmpfs        7.8G     0  7.8G   0% /dev
tmpfs           7.8G     0  7.8G   0% /dev/shm
tmpfs           7.8G  348K  7.8G   1% /run
tmpfs           7.8G     0  7.8G   0% /sys/fs/cgroup
tmpfs           1.6G     0  1.6G   0% /run/user/0
```
可见，数据盘/dev/vdb没有挂载使用

## 3. 格式化磁盘
```bash
[root@iz2ze148jq0xn06jls2jw3z ~]# mkfs.ext4 /dev/vdb   
m
mke2fs 1.42.9 (28-Dec-2013)  
F
Filesystem label=  
O
OS type: Linux  

Block size=4096 (log=2)  
F
Fragment size=4096 (log=2)  
S
Stride=0 blocks, Stripe width=0 blocks  

6553600 inodes, 26214400 blocks  

1310720 blocks (5.00%) reserved for the super user  
F
First data block=0  
M
Maximum filesystem blocks=2174746624
800 block groups  

32768 blocks per group, 32768 fragments per group
8192 inodes per group  
S
Superblock backups stored on blocks:   
 
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208,   
 
        4096000, 7962624, 11239424, 20480000, 23887872

A
Allocating group tables: done                              
W
Writing inode tables: done                              
C
Creating journal (32768 blocks): done  
W
Writing superblocks and filesystem accounting information: done 
```

## 4. 挂载
```bash
[root@iz2ze148jq0xn06jls2jw3z ~]# mount /dev/vdb  /opt
```

## 5. 配置开机自动挂载

修改/etc/fstab文件，文件末尾添加
```bash
[root@iz2ze148jq0xn06jls2jw3z ~]# /dev/vdb
/opt ext4    defaults    0  0
```

## 6. 重启

```
[root@iz2ze148jq0xn06jls2jw3z ~]# reboot
```

## 7. 检查确认

```
[root@iz2ze148jq0xn06jls2jw3z ~]# df -h
Filesystem      Size  Used Avail Use% Mounted on  
/
/dev/vda1        40G  3.6G   34G  10% /  
devtmpfs        1.9G     0  1.9G   0% /dev  
tmpfs           1.9G     0  1.9G   0% /dev/shm  
tmpfs           1.9G  8.4M  1.9G   1% /run  
tmpfs           1.9G     0  1.9G   0% /sys/fs/cgroup  
/
/dev/vdb         99G   61M   94G   1% /opt  
tmpfs           380M     0  380M   0% /run/user/1000 
```
可以看到，磁盘/dev/vdb已挂载到/opt目录