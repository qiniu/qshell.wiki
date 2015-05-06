#简介
`batchrename`命令用来为空间中的文件进行重命名。该操作发生在同一个空间中。
#格式
```
qshell batchrename <Bucket> <OldNewKeyMapFile>
```
#参数

|参数名|描述|
|---------|-----------|
|Bucket|空间名，可以为公开空间或私有空间|
|OldNewKeyMapFile|原文件名和目标文件名对的列表，注意这里目标文件名不可以和原文件名相同，否则对于这个文件来说就是重命名失败。每行的原文件名和目标文件名之间用`\t`分隔。|

#示例
比如我们要将空间`if-pbl`里面的一些文件进行重命名，我们可以指定如下的`OldNewKeyMapFile`的内容：
```
2015/03/22/qiniu.png	test/qiniu.png
2015/photo.jpg	test/photo.jpg
```
上面，我们将`2015/03/22/qiniu.png`重命名为`test/qiniu.png`，诸如此类。
把这个内容保存到文件`torename.txt`中，然后使用如下的命令：
```
$ qshell batchrename if-pbl torename.txt
```
就可以将所有的文件进行重命名了。