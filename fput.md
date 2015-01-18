#简介

`fput`命令用来以`multipart/form-data`的表单方式上传一个文件。

#格式

```
qshell fput <Bucket> <Key> <LocalFile> [MimeType]
```

#参数

|参数名称|描述|可选参数|
|---------|-----------------|----------|
|Bucket|七牛空间名称，可以为公开空间或私有空间|N|
|Key|文件保存在七牛空间的名称|N|
|LocalFile|本地文件的路径|N|
|MimeType|指定文件的MimeType|Y|

#示例
上传本地文件`/Users/jemy/Documents/qiniu.jpg`到空间`if-pbl`里面。
```
qshell fput if-pbl qiniu.jpg /Users/jemy/Documents/qiniu.jpg
```

输出：
```
Put file /Users/jemy/Documents/qiniu.jpg => if-pbl : qiniu.jpg ( FgkB8NQwCUZMhhjy5kt_jPXvVTZV ) success!
```