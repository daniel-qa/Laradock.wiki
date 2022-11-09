Welcome to the Laradock wiki!

## 設定 Configuration [#](https://ithelp.ithome.com.tw/articles/10237053)

* 應用程式設定
```
.env 檔
config/ 資料夾
```

### env 檔
```
.env 是一個常見的 environment variable 設定方式，藉由一個獨立的檔案避免每次都需要重新設定環境變數。

.env 僅能使用 KEY=VALUE 格式，且都需要是字串型式。如果 Value 字串中有包含空白，可以用 "" 將其包括起來。

.利用 env() 這個函式去擷取 environment variable 的值  

 'name' => env('APP_NAME', 'Laravel'),

```
* **取得 config 的值**

在 Laravel 應用程式中，可以利用 config() 取得設定檔中的值。
```
<?php

config('app.name', 'Laravel');
```


## 問題排除

* **[ERROR] Fatal error: Can't open and lock privilege tables: Table 'mysql.user' doesn't exist**
```
* 原因: 為資料表不存在
* 解決方法: 再重新 copy mysql檔進去，或再 import database 一次
```