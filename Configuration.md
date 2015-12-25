需要在config目录，修改以下文件以完成service的初始化配置；

### 1. config/app.php

在最后，添加以下服务声明
```

'providers' => [
    ...,
    Aobo\OSS\AliyunOssFilesystemServiceProvider::class,
];

```


### 2. config/filesystem.php

新增以下配置

```

'oss' => [
            'driver'     => 'oss',
            'access_id'  =>  env('OSS_ACCESS_ID','your id'),
            'access_key' =>  env('OSS_ACCESS_KEY','your key'),
            'bucket'     =>  env('OSS_BUCKET','your bucket'),
            'endpoint'   =>  env('OSS_ENDPOINT','your endpoint'),  // eg. oss-cn-beijing.aliyuncs.com
        ],

```

修改 default 值

```

'default' => 'oss',  //设置OSS为默认存储驱动

```


### 3. 【推荐】 在.env 中配置OSS参数
与2.中的env函数对应

举例
```

OSS_ACCESS_ID=YOURACCESSID
OSS_ACCESS_KEY=YOURACCESSKEY
OSS_BUCKET=YOURBUCKET
OSS_ENDPOINT=oss-cn-beijing.aliyuncs.com

```


**注意：每次安装、修改配置、更新后**
请
````bash
composer dumpautoload  
php artisan cache:clear
````

以避免莫名错误