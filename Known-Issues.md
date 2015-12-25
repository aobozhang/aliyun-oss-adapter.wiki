### 1. 暂不支持 getVisibility / setVisibility 等FlySystem/FileSystem实例方法

目前Adapter中并没有真正实现基于单个文件的访问控制管理

`getVisibility($objectPath)` 与 `setVisibility($objectPath)`

为伪实现。

目前使用Bucket ACL作为Object ACL使用。
在权限敏感的开发中，需要留心这个问题。

注：2.0.1/2.0.2版本的Aliyun OSS SDK 并不支持真正的 `getObjectAcl`和`setObjectAcl`方法；
据说要后续版本实现，一起期待。


### 2. 暂不支持分片上传（后续版本实现）




### 3. 至于为毛使用2.0.1版本SDK

至于为毛使用2.0.1版本SDK而不是更新的2.0.2，请参考以下官方解答：

> 抱歉，2.0.2确实有问题，因为php5.6以下不支持这种形式的常量定义： 
>    const OSS_MAX_PART_SIZE = 5 * 1024 * 1024 * 1024;  
> 之前已经有用户提到，我们已经修复了，马上发布2.0.3会修复这个问题： 
> https://github.com/aliyun/aliyun-oss-php-sdk/commit/fa74d18cac2a8f37764878e45a5c043c082f865e 
