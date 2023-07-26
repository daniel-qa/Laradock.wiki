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

1. 使用 artisan 建立
```
    php artisan make:job Usermailer
```

2. 建立後 Job 會預先引入幾個特徵

Dispatchable: 引入一些 function 供 queue 操作 job

Queueable: 提供方法操作 Job 要放到哪一個 queue 中

InteractsWithQueue: 控制 job 與 queue 關係 e.g. 將 Job 重新加回 queue 中或從中刪除 Job

SerializesModel: (反)序列化 Eloquent model
