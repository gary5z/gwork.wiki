## 1、下载
> 官网：https://nodejs.org/download/release/v11.15.0/
```bash
$ wget https://nodejs.org/download/release/v11.15.0/node-v11.15.0-linux-x64.tar.gz
```

## 2、解压
> 解压到指定目录：/data/server/
```bash
# tar zxvf node-v11.15.0-linux-x64.tar.gz -C /data/server/
```

## 3、配置
```bash
# vim /etc/profile
export PATH=/data/server/node-v11.15.0-linux-x64/bin:$PATH
```

## 4、加载
> 使环境变量配置生效
```bash
$ source /etc/profile
```

## 5、验证
```bash
$ node -v
v11.15.0
```