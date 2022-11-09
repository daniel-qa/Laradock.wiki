Welcome to the Laradock wiki!

## 設定 Configuration [#](https://ithelp.ithome.com.tw/articles/10237053)

* 應用程式設定
```
.env 檔
config/ 資料夾
```

### env 檔
.env 是一個常見的 environment variable 設定方式，藉由一個獨立的檔案避免每次都需要重新設定環境變數。


## 問題排除

* **[ERROR] Fatal error: Can't open and lock privilege tables: Table 'mysql.user' doesn't exist**
```
* 原因: 為資料表不存在
* 解決方法: 再重新 copy mysql檔進去，或再 import database 一次
```