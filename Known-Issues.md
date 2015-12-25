### 1. 暂不支持 getVisibility / setVisibility 等FlySystem/FileSystem实例方法

目前Adapter中并没有真正实现基于单个文件的访问控制管理

`getVisibility($objectPath)` 与 `setVisibility($objectPath)`

为伪实现。

目前使用Bucket ACL作为Object ACL使用。
在权限敏感的开发中，需要留心这个问题。

注：2.0.1/2.0.2版本的Aliyun OSS SDK 并不支持真正的 `getObjectAcl`和`setObjectAcl`方法；
据说要后续版本实现，一起期待。


### 2. 暂不支持分片上传（后续版本实现）


