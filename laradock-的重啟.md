## laradock 的重啟

* 啟動 apache，也會啟動 php-fpm, workspace


```
laradock_workspace_1 is up-to-date
laradock_php-fpm_1 is up-to-date
laradock_apache2_1 is up-to-date
```


* Exit 255 情況下的重啟

**start** 用于启动尚未运行的容器，而 **restart** 用于重启已经运行的容器。

在实际使用中，你可以根据需要选择合适的命令来管理 Laradock 项目中的容器。