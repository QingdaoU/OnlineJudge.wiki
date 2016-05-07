###rsync - remote synchronous(远程同步命令)


rsync是一个快速的,功能相当强大的文件传输工具.它可以通过LAN/WAN快速同步多台主机之间的文件.它每次同步只同步两个文件不同的部分,因此传输速度很快.并且备份文档能保留源文档的权限、属主、属组、时间等属性.


####sync服务器端的配置
在/etc/rsyncd目录下创建如下文件
```
touch /etc/rsyncd/rsyncd.conf          #主配置文件
touch /etc/rsyncd/rsyncd.passwd        #用户名密码文件，一组用户一行，用户名和密码使用 : 分割
```
必须注意的是，rsyncd服务的密码文件权限必须是600
```
chmod 600 /etc/rsyncd/rsyncd.passwd
```

编辑主配置文件 rsyncd.conf 

```
#全局配置

#    全局配置

#    pid file 守护进程pid文件
#    port 守护进程监听端口
#    chroot，提升安全性，客户端连接模块，首先chroot到模块path参数指定的目录下
#    chroot为yes时必须使用root权限，且不能备份path路径外的链接文件
#    read only 只读, 如果是yes的话,则只能从服务器同步到客户端, 不能从客户端同步到服务器端
#    log file 指定rsync发送消息日志文件，而不是发送给syslog，如果不填这个参数默认发送给syslog

pid file = /usr/local/var/run/rsyncd.pid
port = 873
uid = root
gid = root
use chroot = yes
read only = yes
log file = /code/log/rsyncd.log

#模块配置(可配置多个)
[mymodule]
#    path 模块根目录，必须指定
#    list 是否允许列出模块里的内容
#    auth users 模块验证用户名称，可使用空格或者逗号隔开多个用户名
#    sercrets file模块验证密码文件 可放在全局配置里
path = /OnlineJudge/test_case/
list = yes
auth users = mymoduleuser1
secrets file = /etc/rsyncd/rsyncd.passwd
```
 配置密码文件 rsyncd.passwd
```
mymoduleuser1:abc123456
```
启动rsync服务
```
rsync --daemon --config=/etc/rsyncd/rsyncd.conf
```

####rsync 客户端自动与服务器同步数据

在/etc/rsyncd/rsyncd.passwd文件中写入密码
```
abc123456
```

首先需要新建定时任务
```
crontab -e
```
然后写入
```
0 */1 * * * rsync -avz --delete --password-file=/etc/rsyncd/rsyncd.passwd ojrsync@qduoj.com::testcase /home/test_case/
```
就可以实现每隔1小时自动备份
