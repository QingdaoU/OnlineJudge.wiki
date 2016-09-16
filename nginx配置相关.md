为了方便新手部署，oj采用了docker运行nginx的方式，但是这样可能会与机器上的nginx冲突，因为都会监听80端口。

如果机器上已有nginx，那也可以不使用docker中的nginx，而是给已有的nginx添加配置文件。这样启动oj_web_server的命令中就不需要加入docker-compose-nginx.yml这个文件了。

`dockerfiles/oj_web_server/oj.conf`是docker中nginx使用的配置文件，可以修改后放入`/etc/nginx/conf.d`中，然后`nginx -t`确认文件没有错误，然后`service nginx restart`重启nginx。

怎么修改配置文件？

 - `alias /upload`修改为实际的`upload`文件夹的位置，默认是`/home/upload`
 - `alias /static`修改为`static/release`文件夹的位置，默认是`/home/OnlineJudge/static/release`
 - `proxy_pass http://oj_web_server:8080`修改为`proxy_pass http://127.0.0.1:8080`