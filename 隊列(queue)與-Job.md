https://ithelp.ithome.com.tw/articles/10304035

### 一、隊列(queue)與 Job

queue 使用排隊方式將 Job 放入內, 在依照順序先進先出, 依序執行 Job

執行後完後可再對 Job 進行調整 e.g.

過程中有需求將 Job 刪除

修改 Job 排序延遲執行

將 Job 標記已處理

處理失敗標記已執行過一次, 重新放回到 queue 內等待下一次再執行

設定檔 **config/queue.php**

與 Storage 類似, 設定名稱與 儲存方式(driver)、儲存位置... 等

### 二、建立 Job 

* 使用 artisan 建立
```
    php artisan make:job Usermailer
```
