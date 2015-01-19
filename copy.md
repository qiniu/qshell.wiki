#简介
`copy`命令用来为存储在七牛空间中的文件创建副本。

#格式
```
qshell copy <SrcBucket> <SrcKey> <DestBucket> [<DestKey>]
```
#参数

|参数名|描述|可选参数|
|-------|----------|---------|
|SrcBucket|源空间名称|N|
|SrcKey|源文件名称|N|
|DestBucket|目标空间名称，可以和源空间名称相同|N|
|DestKey|目标文件名称，如果是DestBucket和SrcBucket不同的情况下，这个参数可以不填，默认和SrcKey相同|Y|

备注：

1. 如果复制的副本和原文件在同一个空间，那么必须提供不同于原文件的副本文件名
2. 如果复制的副本和原文件不在同一个空间，那么可以不提供副本文件名，默认和原文件名相同。

#描述

1.复制`if-pbl`空间中的`qiniu.jpg`，并保存在`if-pbl`中，新副本文件名为`2015/01/19/qiniu.jpg`:
```
qshell copy if-pbl qiniu.jpg if-pbl 2015/01/19/qiniu.jpg
```
2.复制`if-pbl`空间中的`qiniu.jpg`，并保存在`if-pri`中，新副本文件名和原文件名相同：
```
qshell copy if-pbl qiniu.jpg if-pri
```