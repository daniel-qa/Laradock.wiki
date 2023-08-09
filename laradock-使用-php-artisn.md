## php artisan

直接輸入 **php artisan** 

可以查詢目前可使用指令


### php artisan 說明

**php artisan 是 Laravel 框架中的一個命令行工具**，用於執行各種開發任務，如創建檔案、執行資料庫遷移、生成程式碼、處理測試等等。
Laravel 是一個流行的 PHP Web 框架，它提供了許多方便的功能和工具，讓開發者能夠更輕鬆地建立強大的 Web 應用程式。

php artisan 命令提供了一系列的子命令，每個子命令都用於特定的任務。

以下是一些常見的 php artisan 子命令及其用途：

```
make：用於生成新的程式碼檔案，如控制器、模型、視圖、遷移等。例如：

php artisan make:controller MyController：生成一個新的控制器檔案。
php artisan make:model MyModel：生成一個新的模型檔案。
php artisan make:migration create_table_name：生成一個新的資料庫遷移檔案。
migrate：用於執行資料庫遷移，創建或更新資料庫結構。

php artisan migrate：執行所有尚未執行的遷移。
php artisan migrate:rollback：回滾最後一批遷移操作。
db:seed：用於填充資料庫表格的測試數據。

php artisan db:seed：執行資料庫種子填充。
route：管理應用程式的路由。

php artisan route:list：列出所有註冊的路由。
serve：啟動內置的開發伺服器，用於快速測試應用程式。

php artisan serve：啟動開發伺服器。
test：執行測試。

php artisan test：執行測試套件。
tinker：進入 Laravel Tinker 互動環境，用於操作應用程式的各個組件。

php artisan tinker：啟動 Tinker。
```
這只是 php artisan 的一些基本子命令，Laravel 還提供了許多其他功能，

可通過 php artisan 探索。

該工具能夠大幅簡化 Laravel 項目的開發流程，並提供了一個快速方便的方式來執行各種常見的開發任務。



