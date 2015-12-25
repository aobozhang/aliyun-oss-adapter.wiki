### 1. 暂不支持 getVisibility / setVisibility 等FlySystem/FileSystem实例方法

目前Adapter中的 
`getVisibility($objectPath)` 与 `setVisibility($objectPath)`

为伪实现，是使用Bucket ACL作为Object ACL使用，在权限敏感的开发中，可能会出问题
注：2.0.1/2.0.2版本的Aliyun OSS SDK 并不支持真正的 `getObjectAcl`和`setObjectAcl`方法；
据说要后续版本实现；


### 2. 暂不支持分片上传（稍后实现）


