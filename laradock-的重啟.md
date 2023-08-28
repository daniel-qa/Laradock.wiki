## laradock 的重啟

* 啟動 apache，也會啟動 php-fpm, workspace


```
laradock_workspace_1 is up-to-date
laradock_php-fpm_1 is up-to-date
laradock_apache2_1 is up-to-date
```



* **start** 用于启动尚未运行的容器，而 **restart** 用于重启已经运行的容器。


* 如果你想要一次性启动整个 Laradock 项目中的容器，你应该使用 **up -d** 命令。如果你只想启动某个特定的容器，你可以使用 start 命令。


* **Exit 255** 情況下的重啟

start.sh
```
#!/bin/bash

cd /web/laradock

docker-compose up -d apache2
docker-compose up -d mysql
docker-compose up -d phpmyadmin

# 下面也會一併啟動
#docker-compose up -d php-fpm
#docker-compose up -d workspace
#docker-compose up -d docker-in-docker

```
