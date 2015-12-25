### 作为Storage Facade使用

在页面头部引用Facade
```php
Use Storage;
```

可使用官方Storage的所有方法：

```php
$disk = Storage::disk('oss');

$contents = Storage::get('file.jpg');
$exists   = Storage::exists('file.jpg');
$size     = Storage::size('file1.jpg');
$time     = Storage::lastModified('file1.jpg');

Storage::put('file.jpg', $contents);
Storage::put('file.jpg', $resource);

Storage::copy('old/file1.jpg', 'new/file1.jpg');
Storage::move('old/file1.jpg', 'new/file1.jpg');

//注由于官方SDK实现原因，Prepend和Append操作目前
//通过 读取元数据->修改内存变量->删除元数据->存回存储 的方式实现
//慎重操作大文件
Storage::prepend('file.log', 'Prepended Text');
Storage::append('file.log', 'Appended Text');

Storage::delete('file.jpg');
Storage::delete(['file1.jpg', 'file2.jpg']);

$files = Storage::files($directory);
$files = Storage::allFiles($directory);

$directories = Storage::directories($directory);
// 递归...
$directories = Storage::allDirectories($directory);

//删除目录时会删除目录下所有文件，请慎重操作
Storage::makeDirectory($directory);
Storage::deleteDirectory($directory);

```