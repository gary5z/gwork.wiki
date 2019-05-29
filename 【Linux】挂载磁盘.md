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

## 3. 创建磁盘分区
```bash
[root@iz2ze48xsabxwd411tdl4xz ~]# fdisk /dev/vdb
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0x646ee17b.

Command (m for help): m           // 查看帮助
Command action
   a   toggle a bootable flag
   b   edit bsd disklabel
   c   toggle the dos compatibility flag
   d   delete a partition
   g   create a new empty GPT partition table
   G   create an IRIX (SGI) partition table
   l   list known partition types
   m   print this menu
   n   add a new partition
   o   create a new empty DOS partition table
   p   print the partition table
   q   quit without saving changes
   s   create a new empty Sun disklabel
   t   change a partition's system id
   u   change display/entry units
   v   verify the partition table
   w   write table to disk and exit
   x   extra functionality (experts only)

Command (m for help): p     // 打印分区表，显示磁盘分割情形

Disk /dev/vdb: 536.9 GB, 536870912000 bytes, 1048576000 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x646ee17b

   Device Boot      Start         End      Blocks   Id  System

Command (m for help): n     // 创建分区
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): p       // p:主分区；e：扩展分区
Partition number (1-4, default 1): 1   // 可以创建4个主分区，默认选择1，创建1个主分区
First sector (2048-1048575999, default 2048):    // 扇区，默认2048
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-1048575999, default 1048575999): 
Using default value 1048575999
Partition 1 of type Linux and of size 500 GiB is set

Command (m for help): p      // 再次查看分区情形

Disk /dev/vdb: 536.9 GB, 536870912000 bytes, 1048576000 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x646ee17b

   Device Boot      Start         End      Blocks   Id  System
/dev/vdb1            2048  1048575999   524286976   83  Linux       // 分区创建成功，分区名：/dev/vdb1

Command (m for help): m
Command action
   a   toggle a bootable flag
   b   edit bsd disklabel
   c   toggle the dos compatibility flag
   d   delete a partition
   g   create a new empty GPT partition table
   G   create an IRIX (SGI) partition table
   l   list known partition types
   m   print this menu
   n   add a new partition
   o   create a new empty DOS partition table
   p   print the partition table
   q   quit without saving changes
   s   create a new empty Sun disklabel
   t   change a partition's system id
   u   change display/entry units
   v   verify the partition table
   w   write table to disk and exit
   x   extra functionality (experts only)

Command (m for help): t    // 修改分区类型
Selected partition 1
Hex code (type L to list all codes): L

 0  Empty           24  NEC DOS         81  Minix / old Lin bf  Solaris        
 1  FAT12           27  Hidden NTFS Win 82  Linux swap / So c1  DRDOS/sec (FAT-
 2  XENIX root      39  Plan 9          83  Linux           c4  DRDOS/sec (FAT-
 3  XENIX usr       3c  PartitionMagic  84  OS/2 hidden C:  c6  DRDOS/sec (FAT-
 4  FAT16 <32M      40  Venix 80286     85  Linux extended  c7  Syrinx         
 5  Extended        41  PPC PReP Boot   86  NTFS volume set da  Non-FS data    
 6  FAT16           42  SFS             87  NTFS volume set db  CP/M / CTOS / .
 7  HPFS/NTFS/exFAT 4d  QNX4.x          88  Linux plaintext de  Dell Utility   
 8  AIX             4e  QNX4.x 2nd part 8e  Linux LVM       df  BootIt         
 9  AIX bootable    4f  QNX4.x 3rd part 93  Amoeba          e1  DOS access     
 a  OS/2 Boot Manag 50  OnTrack DM      94  Amoeba BBT      e3  DOS R/O        
 b  W95 FAT32       51  OnTrack DM6 Aux 9f  BSD/OS          e4  SpeedStor      
 c  W95 FAT32 (LBA) 52  CP/M            a0  IBM Thinkpad hi eb  BeOS fs        
 e  W95 FAT16 (LBA) 53  OnTrack DM6 Aux a5  FreeBSD         ee  GPT            
 f  W95 Ext'd (LBA) 54  OnTrackDM6      a6  OpenBSD         ef  EFI (FAT-12/16/
10  OPUS            55  EZ-Drive        a7  NeXTSTEP        f0  Linux/PA-RISC b
11  Hidden FAT12    56  Golden Bow      a8  Darwin UFS      f1  SpeedStor      
12  Compaq diagnost 5c  Priam Edisk     a9  NetBSD          f4  SpeedStor      
14  Hidden FAT16 <3 61  SpeedStor       ab  Darwin boot     f2  DOS secondary  
16  Hidden FAT16    63  GNU HURD or Sys af  HFS / HFS+      fb  VMware VMFS    
17  Hidden HPFS/NTF 64  Novell Netware  b7  BSDI fs         fc  VMware VMKCORE 
18  AST SmartSleep  65  Novell Netware  b8  BSDI swap       fd  Linux raid auto
1b  Hidden W95 FAT3 70  DiskSecure Mult bb  Boot Wizard hid fe  LANstep        
1c  Hidden W95 FAT3 75  PC/IX           be  Solaris boot    ff  BBT            
1e  Hidden W95 FAT1 80  Old Minix      
Hex code (type L to list all codes): 83   // 设置83分区类型为Linux
Changed type of partition 'Linux' to 'Linux'

Command (m for help): w                   // w是保存退出；q是不保存退出
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
[root@iz2ze48xsabxwd411tdl4xz ~]# fdisk -l           // 再次查看磁盘分区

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
Disk label type: dos
Disk identifier: 0x646ee17b

   Device Boot      Start         End      Blocks   Id  System
/dev/vdb1            2048  1048575999   524286976   83  Linux
```
## 4. 格式化分驱，建立文件系统ext4
mke2fs /dev/sdb1   #默认是ext2，此命令是创建文件系统
mke2fs -j /dev/sdb1 #-j 是ext3
mke2fs  -t ext4 /dev/sdb1 #ext4创建文件系统
e2fsck  -p  /dev/sdb1 #检查文件系统 ：文件、扇区是否有错误 参数-p 是自动修复
tune2fs -l /dev/sdb1  #查看文件系统的详细信息
　　-l 查看详细信息
　　-c 30 /dev/sdb1 设置多少次检查（挂载多少次检测）
　　-i 70d /dev/sdb1 70天检查(多少天检测)
e2label /dev/sdb1 www-data  #指定转标
findfs www-data #查找转标

```bash
[root@iz2ze148jq0xn06jls2jw3z ~]# mkfs.ext4 /dev/vdb1    // 设置文件类型为ext4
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

## 5. 挂载
```bash
[root@iz2ze148jq0xn06jls2jw3z ~]# mount /dev/vdb1  /alidata
```

## 5. 设置开机自动挂载

修改/etc/fstab文件，文件末尾添加
```bash
[root@iz2ze48xsabxwd411tdl4xz alidata]# vim /etc/fstab
#
# /etc/fstab
# Created by anaconda on Sun Oct 15 15:19:00 2017
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
UUID=eb448abb-3012-4d8d-bcde-94434d586a31 /                       ext4    defaults        1 1
/dev/vdb1       /alidata      ext4   defaults   1 1
```
第一列也可以使用uuid，查看UUID的命令：
```bash
[root@iz2ze48xsabxwd411tdl4xz mysql]# blkid
/dev/vda1: UUID="eb448abb-3012-4d8d-bcde-94434d586a31" TYPE="ext4" 
/dev/vdb1: UUID="2cc70553-a661-4e4e-84ca-9133c63aa112" TYPE="ext4"
```


## 6. 重启
Init 6和reboot都是重新启动机器
"init 6" 基于一系列/etc/inittab文件，并且每个应用都会有一个相应shutdown脚本。
'init 6' 调用一系列shutdown脚本(/etc/rc0.d/K*)来使系统优雅关机;
'reboot'并不执行这些过程，reboot更是一个kernel级别的命令，不对应用使用shutdown脚本。 .
我们应该在通常情况下使用 init 6.

``` bash
[root@iz2ze148jq0xn06jls2jw3z ~]# init 6
```

## 7. 检查确认

```
[root@iz2ze48xsabxwd411tdl4xz ~]# fdisk -l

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
Disk label type: dos
Disk identifier: 0x646ee17b

   Device Boot      Start         End      Blocks   Id  System
/dev/vdb1            2048  1048575999   524286976   83  Linux
[root@iz2ze48xsabxwd411tdl4xz alidata]# df -lh
Filesystem      Size  Used Avail Use% Mounted on
/dev/vda1        40G  1.6G   36G   5% /
devtmpfs        7.8G     0  7.8G   0% /dev
tmpfs           7.8G     0  7.8G   0% /dev/shm
tmpfs           7.8G  336K  7.8G   1% /run
tmpfs           7.8G     0  7.8G   0% /sys/fs/cgroup
/dev/vdb1       493G   73M  467G   1% /alidata
tmpfs           1.6G     0  1.6G   0% /run/user/0
[root@iz2ze48xsabxwd411tdl4xz alidata]#
```
可以看到，磁盘/dev/vdb已挂载到/opt目录