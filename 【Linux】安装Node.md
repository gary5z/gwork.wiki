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

## 6、安装cnpm
```bash
$ npm install -g cnpm --registry=https://registry.npm.taobao.org
```

## 7、验证cnpm
```bash
$ cnpm -v
cnpm@7.1.0 (/data/server/node-v11.15.0-linux-x64/lib/node_modules/cnpm/lib/parse_argv.js)
npm@6.14.15 (/data/server/node-v11.15.0-linux-x64/lib/node_modules/cnpm/node_modules/npm/lib/npm.js)
node@11.15.0 (/data/server/node-v11.15.0-linux-x64/bin/node)
npminstall@5.2.1 (/data/server/node-v11.15.0-linux-x64/lib/node_modules/cnpm/node_modules/npminstall/lib/index.js)
prefix=/data/server/node-v11.15.0-linux-x64 
linux x64 3.10.0-1160.15.2.el7.x86_64 
registry=https://registry.npmmirror.com
```
