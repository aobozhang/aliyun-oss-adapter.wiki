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