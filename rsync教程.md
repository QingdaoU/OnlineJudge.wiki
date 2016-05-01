###rsync - remote synchronous(远程同步命令)


rsync是一个快速的,功能相当强大的文件传输工具.它可以通过LAN/WAN快速同步多台主机之间的文件.它每次同步只同步两个文件不同的部分,因此传输速度很快.并且备份文档能保留源文档的权限、属主、属组、时间等属性.


####sync服务器端的配置
在/etc/rsyncd目录下创建如下文件
```
touch /etc/rsyncd/rsyncd.conf          #主配置文件
touch /etc/rsyncd/rsyncd.passwd        #用户名密码文件，一组用户一行，用户名和密码使用 : 分割
touch /etc/rsyncd/rsyncd.motd          #非必须，连接上rsyncd显示的欢迎信息，此文件可不创建
```
必须注意的是，rsyncd服务的密码文件权限必须是600
```
chmod 600 /etc/rsyncd/rsyncd.secrets
```

编辑主配置文件 rsyncd.conf 

```
#全局配置

#    全局配置

#    pid file 守护进程pid文件
#    port 守护进程监听端口
#    address 守护进程监听ip
pid file = /usr/local/var/run/rsyncd.pid
port = 873
address = 192.168.1.2
#rsyncd 守护进程运行系统用户全局配置，也可在具体的块中独立配置,
uid = root
gid = root
#允许 chroot，提升安全性，客户端连接模块，首先chroot到模块path参数指定的目录下
#chroot为yes时必须使用root权限，且不能备份path路径外的链接文件
use chroot = yes
#只读, 如果是yes的话,则不能从客户端同步到服务器端
read only = no
#允许访问rsyncd服务的ip，ip端或者单独ip之间使用空格隔开
hosts allow = 192.168.10.10/255.255.255.0 192.162.11.1 182.11.11.1/255.255.255.0
#不允许访问rsyncd服务的ip，*是全部(不涵盖在hosts allow中声明的ip，注意和hosts allow的先后顺序)
hosts deny = *
#客户端最大连接数
max connections = 5
#欢迎文件路径，可选的
motd file = /etc/rsyncd/rsyncd.motd

#日志相关
#    log file 指定rsync发送消息日志文件，而不是发送给syslog，如果不填这个参数默认发送给syslog
#    transfer logging 是否记录传输文件日志
#    timeout连接超时时间
log file = /usr/local/logs/rsyncd.log
transfer logging = yes
timeout = 300


#    模块配置(可配置多个)
#模块 模块名称必须使用[]环绕，比如要访问data1,则地址应该是root@192.168.10.10::mymodule
[mymodule]
#模块根目录，必须指定
path = /home/username
#是否允许列出模块里的内容
list = yes
#忽略错误
#ignore errors
#模块验证用户名称，可使用空格或者逗号隔开多个用户名
auth users = mymoduleuser1
#模块验证密码文件 可放在全局配置里
secrets file = /etc/rsyncd/rsyncd.passwd
#注释
comment = some description about this moudle
#排除目录，多个之间使用空格隔开
exclude = test1/ test2/
```
 配置密码文件 rsyncd.passwd
```
mymoduleuser1:abc123456
```
启动rsync服务
```
rsync --daemon --config=/etc/rsyncd.conf
```

####rsync 客户端自动与服务器同步数据

首先需要新建定时任务
```
crontab -e
```
然后写入
```
0 */1 * * * rsync -avz --delete --progress --password-file=/home/root/rsync.pwd root@192.168.10.10::mymodule  ~/backup
```
就可以实现每隔1小时自动备份
