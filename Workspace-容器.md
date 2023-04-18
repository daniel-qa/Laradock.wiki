https://ericwu.asia/archives/318

Laradock 已經幫我們把開發環境和工具都封裝在容器裡，也就是說本機不需要再去安裝什麼 PHP、Composer 之類的指令也可以快快樂樂的開發使用，也就是說我們只要下指令進入容器內就好


我們同用用docker-compose exec來進到 workspace 容器裡面。
```
docker-compose exec -u laradock workspace /bin/bash
```

我們使用 laradock 登入workspace容器(-u/--user)。laradock 預設用於開發的使用者帳號，如果不加上這個選項，會使用最高管理權限登入(root)。透過使用這個帳號登入，未來可能可以省去一些不必要的麻煩(ex:宿主機和虛擬機掛載目錄的權限問題)。