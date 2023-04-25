* [**Nginx**](https://github.com/daniel-qa/Laradock/wiki/Nginx)

### [Workspace 容器](https://github.com/daniel-qa/Laradock/wiki/Workspace-%E5%AE%B9%E5%99%A8)
### [composer](https://github.com/daniel-qa/Laradock/wiki/Composer)

 * [使用 Composer 管理 PHP 套件]()

## [設定 Configuration](https://github.com/daniel-qa/Laradock/wiki/%E8%A8%AD%E5%AE%9A-Configuration#%E8%A8%AD%E5%AE%9A-configuration-) [#](https://ithelp.ithome.com.tw/articles/10237053)


## Rebuilding

--no-cache 如果您想要完全重建 ( docker-compose build --no-cache {container-name})，您可以使用該選項。

Go to laradock dir
```
docker-compose build --no-cache php-fpm 
docker-compose build --no-cache nginx
docker-compose build --no-cache php-apache


docker-compose build --no-cache mysql
docker-compose up -d  mysql
```

* ex2
```
docker-compose down
docker-compose build --no-cache {name_of_image}
docker-compose up -d nginx mysql redis phpmyadmin
```


## 問題排除

* **[ERROR] Fatal error: Can't open and lock privilege tables: Table 'mysql.user' doesn't exist**
```
* 原因: 為資料表不存在
* 解決方法: 再重新 copy mysql檔進去，或再 import database 一次
```

* **ERROR: Service 'workspace' failed to build : Build failed**
```
* 解決方法:
docker-compose build --no-cache workspace
```