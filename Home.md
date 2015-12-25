#欢迎来到 aliyun-oss-adapter wiki!

Aliyun-OSS-adapter是基于官方 aliyuncs/oss-sdk-php 2.0.1版SDK的封装；

安装后，就可以在laravel中这样：

````php
use Storage;

return Storage::allFiles();

/** [
 * "a.file",
 * "b.file",
 * "c.file",
 * "d.file",
 * "e.file"
 * ]
**/
````



````json
    "require": {
      "php": ">=5.5.9",
      "laravel/framework": "~5.0",
      "league/flysystem": "~1.0",
      "aliyuncs/oss-sdk-php": "2.0.1"
    },

````


####至于为毛使用2.0.1版本SDK而不是更新的2.0.2，请参考以下官方解答：

> 抱歉，2.0.2确实有问题，因为php5.6以下不支持这种形式的常量定义： 
>    const OSS_MAX_PART_SIZE = 5 * 1024 * 1024 * 1024;  
> 之前已经有用户提到，我们已经修复了，马上发布2.0.3会修复这个问题： 
> https://github.com/aliyun/aliyun-oss-php-sdk/commit/fa74d18cac2a8f37764878e45a5c043c082f865e 
