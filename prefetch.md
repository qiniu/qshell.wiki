#简介
`prefetch`指令根据七牛的公开API [prefetch](http://developer.qiniu.com/docs/v6/api/reference/rs/prefetch.html) 更新七牛空间中的某个文件。配置了镜像存储的空间，在一个文件首次回源源站拉取资源后，就不再回源了。如果源站更新了一个文件，那么这个文件不会自动被同步更新到七牛空间，这个时候需要使用`prefetch`去主动拉取一次这个文件的新内容回来覆盖七牛空间中的旧文件。

#格式
```
qshell [-d] prefetch <Bucket> <Key>
```
#参数

|参数名|描述|可选参数|
|-----|-----|------|
|Bucket|空间名称，可以为公开空间或者私有空间|N|
|Key|空间中文件的名称|N|

#示例
```
qshell prefetch if-pbl qiniu.png
```