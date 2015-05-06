#简介
`batchchgm`命令用来批量修改七牛空间中文件的MimeType。
#格式
```
qshell batchchgm <Bucket> <KeyMimeMapFile>
```
#参数

|参数名|描述|
|---------|-----------|
|Bucket|空间名，可以为公开空间或私有空间|
|KeyMimeMapFile|文件名称和新的MimeType对的列表，每一行是`key\tmimeType`格式。|

#示例
