#简介
`saveas`命令为实时处理并且希望将处理结果存储到空间中的资源提供了一个快速生成链接的方式。一般用在图片实时处理并同时持久化的过程中，因为这个操作需要签名。

#格式
```
qshell saveas <PublicUrlWithFop> <SaveBucket> <SaveKey>
```
#参数

|参数名|描述|
|-----|-----|
|PublicUrlWithFop|带实时处理指令的资源公开外链|
|SaveBucket|处理结果保存的空间|
|SaveKey|处理结果保存的文件名字|


#示例
1.我们需要对空间`if-pbl`里面的文件`qiniu.png`进行实时处理并且把结果保存在空间`if-pbl`中，保存的文件名字为`qiniu_1.jpg`。
我们可以用如下指令：
```
$ qshell saveas 'http://if-pbl.qiniudn.com/qiniu.png?imageView2/0/format/jpg' 'if-pbl' 'qiniu_1.jpg'
```
生成的结果外链：
```
http://if-pbl.qiniudn.com/qiniu.png?imageView2/0/format/jpg|saveas/aWYtcGJsOnFpbml1XzEuanBn/sign/TQt-iplt8zbK3LEHMjNYyhh6PzxkbelZFRMl10MM:Rits4ikIlxTig5h0N3jAPbGdmmQ=
```
从上面的结果看，该命令自动为外链加上了saveas参数并且做了签名。