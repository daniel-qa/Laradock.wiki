* [cpu memory limit](https://github.com/daniel-qa/Laradock/wiki/cpu-memory-limit)

* [重新讀取 .env](重新讀取.env)

* [啟動/停止指定服務](https://github.com/daniel-qa/Laradock/wiki/%E5%95%9F%E5%8B%95-%E5%81%9C%E6%AD%A2%E6%8C%87%E5%AE%9A%E6%9C%8D%E5%8B%99)


* [NODE，NPM INSTALL安裝問題](https://github.com/daniel-qa/Laradock/wiki/NODE%EF%BC%8CNPM-INSTALL%E5%AE%89%E8%A3%9D%E5%95%8F%E9%A1%8C)

* [laradock 的目錄權限設定](https://github.com/daniel-qa/Laradock/wiki/laradock-%E7%9A%84%E7%9B%AE%E9%8C%84%E6%AC%8A%E9%99%90%E8%A8%AD%E5%AE%9A)

* [laradock 的重啟](https://github.com/daniel-qa/Laradock/wiki/laradock-%E7%9A%84%E9%87%8D%E5%95%9F)
* [laradock 使用 php artisn](https://github.com/daniel-qa/Laradock/wiki/laradock-%E4%BD%BF%E7%94%A8-php-artisn)
* [laradock 使用 Redis](https://github.com/daniel-qa/Laradock/wiki/laradock-%E4%BD%BF%E7%94%A8-Redis)
> * [laravel-horizon 中安装 phpredis](https://github.com/daniel-qa/Laradock/wiki/laravel%E2%80%90horizon-%E4%B8%AD%E5%AE%89%E8%A3%85-phpredis)
* [laradock 使用 php-worker](https://github.com/daniel-qa/Laradock/wiki/laradock-%E4%BD%BF%E7%94%A8-php%E2%80%90worker)
> - [Laradock 中如何使用 queue](https://github.com/daniel-qa/Laradock/wiki/Laradock-%E4%B8%AD%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8-queue) 
> - [queue 的 schuldr 和 worker差別](https://github.com/daniel-qa/Laradock/wiki/queue-%E7%9A%84-schuldr-%E5%92%8C-worker%E5%B7%AE%E5%88%A5)
* [Debug Mode](https://github.com/daniel-qa/Laradock/wiki/Debug-Mode)
* [專案Clone](https://github.com/daniel-qa/Laradock/wiki/%E5%B0%88%E6%A1%88Clone)

* [**Nginx**](https://github.com/daniel-qa/Laradock/wiki/Nginx)

* [Varnish HTTP-Cache](https://github.com/daniel-qa/Laradock/wiki/Varnish-HTTP-Cache)

* [專案使用快取](https://github.com/daniel-qa/Laradock/wiki/%E5%B0%88%E6%A1%88%E4%BD%BF%E7%94%A8%E5%BF%AB%E5%8F%96)

### [Workspace 容器](https://github.com/daniel-qa/Laradock/wiki/Workspace-%E5%AE%B9%E5%99%A8)
### [Composer](https://github.com/daniel-qa/Laradock/wiki/Composer)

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


## [問題排除](https://github.com/daniel-qa/Laradock/wiki/%E5%95%8F%E9%A1%8C%E6%8E%92%E9%99%A4)