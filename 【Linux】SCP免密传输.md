服务器A需要传输文件至B：即A生成密钥，B保存密钥

1.A服务器生成密钥，一般已有生成密钥，若无，ssh-keygen -t rsa

2.将A服务器的pub公钥添加到B服务器authorized_keys文件
```bash
scp .ssh/id_rsa.pub root@192.168.0.2:~/.ssh/authorized_keys   (输入B服务器密码)（服务器一般是root目录下.ssh）

　（若B服务器已存在authorized_keys ）:

　　scp ~/.ssh/id_rsa.pub root@192.168.0.2:~/.ssh/s.pub   (输入B服务器密码)

　　cat ~/.ssh/s.pub >> ~/.ssh/authorized_keys

　　最后一步：如果是第一次生成authorized_keys，需要授权：chmod 600 authorized_keys
```