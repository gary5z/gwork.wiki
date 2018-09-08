## 下载安装包
- apache-tomcat-8.0.53.tar.gz

## 解压
```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# tar zxvf apache-tomcat-8.0.53.tar.gz 
```
## 配置环境变量

```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# vim ~/.bash_profile 
export CATALINA_HOME=/opt/apache-tomcat-8.0.53
```

## 使环境变量生效

```bash
[root@iz2ze148jq0xn06jls2jw3z opt]# source  ~/.bash_profile
```

## 设置内存
```bash
[root@iz2ze148jq0xn06jls2jw3z bin]# vim startup.sh
JAVA_OPTS="$JAVA_OPTS -Xms1200m -Xmx1200m -Xss1024K -XX:MetaspaceSize=128m -XX:MaxMetaspaceSize=256m"

exec "$PRGDIR"/"$EXECUTABLE" start "$JAVA_OPTS" "$@"
```

## 启动
```bash
[root@iz2ze148jq0xn06jls2jw3z bin]# ./startup.sh 
Using CATALINA_BASE:   /opt/apache-tomcat-8.0.53
Using CATALINA_HOME:   /opt/apache-tomcat-8.0.53
Using CATALINA_TMPDIR: /opt/apache-tomcat-8.0.53/temp
Using JRE_HOME:        /opt/jdk1.8.0_171/jre
Using CLASSPATH:       /opt/apache-tomcat-8.0.53/bin/bootstrap.jar:/opt/apache-tomcat-8.0.53/bin/tomcat-juli.jar
Tomcat started.
```

