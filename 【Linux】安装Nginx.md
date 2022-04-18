## 一、准备
操作系统版本：CentOS Linux release 7.6.1810。

安装方式：
* 下载安装
* yum安装

## 二、下载安装
### 1、下载

> 官网：http://nginx.org/en/download.html
```bash
[root@ecs-fa50 install]# wget http://nginx.org/download/nginx-1.20.2.tar.gz
--2022-04-18 21:46:58--  http://nginx.org/download/nginx-1.20.2.tar.gz
Resolving nginx.org (nginx.org)... 3.125.197.172, 52.58.199.22, 2a05:d014:edb:5702::6, ...
Connecting to nginx.org (nginx.org)|3.125.197.172|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1062124 (1.0M) [application/octet-stream]
Saving to: ‘nginx-1.20.2.tar.gz’

100%[=====================================================================================================================================================>] 1,062,124    788KB/s   in 1.3s   

2022-04-18 21:47:00 (788 KB/s) - ‘nginx-1.20.2.tar.gz’ saved [1062124/1062124]
```

### 2、安装依赖
> 依赖包：gcc gcc-c++ zlib zlib-devel openssl openssl--devel pcre pcre-devel
```bash
[root@wusc001 install]# yum -y install gcc gcc-c++ zlib zlib-devel openssl openssl--devel pcre pcre-devel
```

### 3、解压
```bash
[root@wusc001 install]# tar zxvf nginx-1.20.2.tar.gz
```

### 4、配置
> 进入文件夹目录nginx-1.20.2
```bash
[root@wusc001 nginx-1.20.2]# ./configure --prefix=/usr/local/nginx
```

### 5、编译
> 下面就通过make来编译，make是自动编译，会根据Makefile中描述的内容来进行编译。
```bash
[root@wusc001 nginx-1.20.2]# make
```

### 6、安装
```bash
[root@wusc001 nginx-1.20.2]# make install
```

### 7、启动
```bash
[root@wusc001 nginx-1.20.2]# /usr/local/nginx/sbin/nginx
```

### 8、测试验证
> 可以通过curl命令进行测试
```bash
[root@wusc001 nginx-1.20.2]# curl -v http://localhost
* About to connect() to localhost port 80 (#0)
*   Trying ::1...
* Connection refused
*   Trying 127.0.0.1...
* Connected to localhost (127.0.0.1) port 80 (#0)
> GET / HTTP/1.1
> User-Agent: curl/7.29.0
> Host: localhost
> Accept: */*
> 
< HTTP/1.1 200 OK
< Server: nginx/1.20.2
< Date: Mon, 18 Apr 2022 14:07:08 GMT
< Content-Type: text/html
< Content-Length: 612
< Last-Modified: Tue, 16 Nov 2021 15:03:30 GMT
< Connection: keep-alive
< ETag: "6193c842-264"
< Accept-Ranges: bytes
< 
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
    body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
    }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
* Connection #0 to host localhost left intact
```

## 二、yum安装

### 1、安装epel-release源
```bash
[root@wusc001 install]# yum -y install epel-release 
```

### 2、设置nginx安装源
> 配置nginx的yum安装源，参见：http://nginx.org/en/linux_packages.html#stable
```bash
[root@localhost ~]# vim /etc/yum.repos.d/nginx.repo
[nginx]
name=nginx repo
baseurl=http://nginx.org/packages/centos/$releasever/$basearch/
gpgcheck=0
enabled=1
```

### 3、安装nginx
> 通过yum命令安装nginx
```bash
[root@wusc001 install]# yum install nginx -y
```

### 4、启用nginx服务
> 支持通过systemctl命令启停服务
```bash
[root@wusc001 install]# systemctl enable nginx
Created symlink from /etc/systemd/system/multi-user.target.wants/nginx.service to /usr/lib/systemd/system/nginx.service.
```

### 5、启动nginx
```bash
[root@wusc001 install]# systemctl start nginx
```

### 6、查看状态
```bash
[root@wusc001 install]# systemctl status nginx
● nginx.service - nginx - high performance web server
   Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; vendor preset: disabled)
   Active: active (running) since Wed 2018-09-26 15:59:41 CST; 3s ago
     Docs: http://nginx.org/en/docs/
  Process: 6621 ExecStart=/usr/sbin/nginx -c /etc/nginx/nginx.conf (code=exited, status=0/SUCCESS)
 Main PID: 6622 (nginx)
    Tasks: 2
   Memory: 1.5M
   CGroup: /system.slice/nginx.service
           ├─6622 nginx: master process /usr/sbin/nginx -c /etc/nginx/nginx.conf
           └─6623 nginx: worker process
 
Sep 26 15:59:41 FreeRadius4 systemd[1]: Starting nginx - high performance web server...
Sep 26 15:59:41 FreeRadius4 systemd[1]: Started nginx - high performance web server.
```


