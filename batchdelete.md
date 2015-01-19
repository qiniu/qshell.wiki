#简介
`batchdelete`命令用来根据一个七牛空间中的文件名列表来批量删除空间中的这些文件。
#格式
```
qshell batchdelete <Bucket> <KeyListFile>
```
#参数

|参数名|描述|
|---------|-----------|
|Bucket|空间名，可以为公开空间或私有空间|
|KeyListFile|文件列表文件，该列表文件只要保证第一列是文件名即可，每个列用`\t`分隔，可以直接使用`listbucket`的结果。|

#示例
删除空间`if-pbl`中的所有文件：

```
qshell listbucket if-pbl if-pbl.list.txt
qshell batchdelete if-pbl if-pbl.list.txt
```