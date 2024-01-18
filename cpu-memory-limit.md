# cpu memory limit

```
  deploy:
    resources:
      limits:
        cpus: "0.50"
        memory: "150M"

```
```
services:
  php-fpm:
    image: laradock/php-fpm:latest
    container_name: my-php-fpm
    cpus: "0.5"
    mem_limit: "512M"
```

## PHP　Memory 限制

* php.ini

> 進入容器後，你可以使用以下命令找到 php.ini 文件的位置：

> php --ini

```
; Maximum amount of memory a script may consume (128MB)
; http://php.net/memory-limit
memory_limit = 128M
```

/usr/local/etc/php/php.ini

> 找到 php.ini 後

> 使用 grep "memory" php.ini 

> 取得 memory limit

```
; Maximum amount of memory a script may consume (128MB)
; http://php.net/memory-limit
memory_limit = 256M
``` 

