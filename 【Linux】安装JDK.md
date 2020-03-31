## 下载Linux版本安装包
- jdk-8u171-linux-x64.tar.gz

## FTP上传Linux服务器

## tar命令解压tar.gz安装包
```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# tar zxvf jdk-8u171-linux-x64.tar.gz
```

## 配置系统环境变量

```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# vim /etc/profile
export JAVA_HOME=/usr/java/jdk/jdk1.8.0_171
export JRE_HOME=$JAVA_HOME/jre
export CLASSPATH=.:$JAVA_HOME/lib:$JRE_HOME/lib:$CLASSPATH
export PATH=$JAVA_HOME/bin:$JRE_HOME/bin:$JAVA_HOME:$PATH
```

## 使环境变量生效

```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# source /etc/profile
```