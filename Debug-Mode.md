* 问题

网站页面出现报错，有且只有一条信息：
```
whoops looks like something went wrong.
```

解决
看到这条报错信息，说明网站用的框架是PHP的laravel。因为没有打开调试模式，所以看不到详细的报错信息。

此时只需找到/config/app.php文件，

将其中的
```
'debug' => env('APP_DEBUG', false)修改为'debug' => env('APP_DEBUG', true)。
```

如果保存上传测试还是不行，则看下根目录下是否有.env文件，有的话，
```
打开将其中的 APP_DEBUG=false 修改为 APP_DEBUG=true 即可
```