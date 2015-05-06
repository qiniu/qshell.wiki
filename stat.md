#简介
`stat`指令根据七牛的公开API [stat](http://developer.qiniu.com/docs/v6/api/reference/rs/stat.html) 来获取空间中的一个文件的基本信息，包括文件的名称，保存的时间，hash值，文件的大小和MimeType。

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
获取空间`if-pbl`中文件`qiniu.png`的基本信息：

```
$qshell stat if-pbl qiniu.png
```
输出
```
Bucket:             if-pbl
Key:                qiniu.png
Hash:               FrUHIqhkDDd77-AtiDcOwi94YIeM
Fsize:              5331
PutTime:            14285516077733591
MimeType:           image/jpeg
```