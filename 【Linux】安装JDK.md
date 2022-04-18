## 1、下载
> 官网：https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html

```
# wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://download.oracle.com/otn-pub/java/jdk/8u141-b15/336fa29ff2bb4ef291e347e091f7f4a7/jdk-8u141-linux-x64.tar.gz"
```

## 2、解压
> tar命令解压tar.gz安装包
```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# tar zxvf jdk-8u171-linux-x64.tar.gz
```

## 3、配置
> 配置系统环境变量
```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# vim /etc/profile
export JAVA_HOME=/usr/java/jdk/jdk1.8.0_171
export JRE_HOME=$JAVA_HOME/jre
export CLASSPATH=.:$JAVA_HOME/lib:$JRE_HOME/lib:$CLASSPATH
export PATH=$JAVA_HOME/bin:$JRE_HOME/bin:$JAVA_HOME:$PATH
```

## 4、加载
> 使环境变量生效
```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# source /etc/profile
```