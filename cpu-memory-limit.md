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