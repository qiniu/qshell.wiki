#简介
`move`命令可以将一个空间中的文件移动到另外一个空间中，也可以对同一空间中的文件重命名。注意：移动文件仅支持在同一个帐号下面的空间中移动。

#格式
```
qshell move <SrcBucket> <SrcKey> <DestBucket> <DestKey>
```
#参数
|参数名|描述|
|--------|----------|
|SrcBucket|源空间名称|
|SrcKey|源文件名称|
|DestBucket|目标空间名称|
|DestKey|目标文件名称|

#示例
1.将空间`if-pbl`中的`qiniu.jpg`移动到`if-pri`中：
```
qshell move if-pbl qiniu.jpg if-pri qiniu.jpg
```
2.将空间`if-pbl`中的`qiniu.jpg`重命名为`2015/01/19/qiniu.jpg`:
```
qshell move if-pbl qiniu.jpg if-pbl 2015/01/19/qiniu.jpg
```
3.将空间`if-pbl`中的`qiniu.jpg`移动到`if-pri`中，并命名为`2015/01/19/qiniu.jpg`:
```
qshell move if-pbl qiniu.jpg if-pri 2015/01/19/qiniu.jpg
```