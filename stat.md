#简介
`stat`指令根据七牛的公开API [stat](http://developer.qiniu.com/docs/v6/api/reference/rs/stat.html) 来获取七牛空间中一个文件的基本信息，这些信息包括，文件名称，文件的hash，文件的大小，上传时间，MimeType类型。

#格式
```
qshell stat <Bucket> <Key>
```
#参数

|参数名|描述|
|-----|-----|
|Bucket|空间名称，可以为公开空间或者私有空间|
|Key|空间中的文件名|

#示例
获取`qdisk`空间里面的`qshell v1.2.1.zip`的基本信息：
```
 qshell stat qdisk "qshell v1.2.1.zip"
```

输出：
```
Bucket:             qdisk
Key:                qshell v1.2.1.zip
Hash:               lnvnHT8wtnCVNewLRaxcxiiuV_Lu
Fsize:              14500791
PutTime:            14216353338408090
MimeType:           application/zip
```