#简介
`rput`命令使用七牛支持的分片上传的方式来上传一个文件，一般文件大小较大的情况下，可以使用分片上传来有效地保证文件上传的成功。

#格式
```
qshell rput <Bucket> <Key> <LocalFile> [MimeType] [UpHost]
```
#参数

|参数名称|描述|可选参数|
|---------|-----------------|----------|
|Bucket|七牛空间名称，可以为公开空间或私有空间|N|
|Key|文件保存在七牛空间的名称|N|
|LocalFile|本地文件的路径|N|
|Overwrite|是否覆盖空间已有文件，默认为`false`|Y|
|MimeType|指定文件的MimeType|Y|
|UpHost|上传入口地址，默认 http://up.qiniu.com|Y|

**关于`up_host`的可选值：**

在选择`up_host`的时候，可以参考如下选项，另外在上传之前，可以用`ping`来测试一下所选择的域名来判断当前的网络情况。

|场景|值|
|------|-------|
|从自己的电脑上传| http://upload.qiniu.com |
|从服务器上传| http://up.qiniu.com |
|从海外上传| http://up.qiniug.com |
|默认，不设置| http://up.qiniu.com |

#示例

1.上传本地文件`/Users/jemy/Documents/qiniu.mp4`到空间`if-pbl`里面。

```
$ qshell rput if-pbl qiniu.mp4 /Users/jemy/Documents/qiniu.mp4
```
输出：
```
[Block 6=>93.75%], [Block 7=>70.31%], [Block 7=>70.31%], [Block 7=>70.31%]
Put file /Users/jemy/Documents/qiniu.mp4 => if-pbl : qiniu.mp4 ( lhsawSRA9-0L8b0s-cXmojaMhGqn ) success!
```

2.上传本地文件`/Users/jemy/Documents/qiniu.mp4`到空间`if-pbl`里面，带前缀`2015/01/18/`，并且指定`MimeType`参数为`video/mp4`

```
$ qshell rput if-pbl 2015/01/18/qiniu.mp4 /Users/jemy/Documents/qiniu.mp4 video/mp4
```
输出：
```
[Block 6=>93.75%], [Block 6=>75.00%], [Block 6=>68.75%], [Block 7=>70.31%]
Put file /Users/jemy/Documents/qiniu.mp4 => if-pbl : 2015/01/18/qiniu.mp4 ( lhsawSRA9-0L8b0s-cXmojaMhGqn ) success!
```

3.上传本地文件`/Users/jemy/Documents/qiniu.mp4`到空间`if-pbl`里面，可以指定上传入口`http://up.qiniu.com`。

```
$ qshell rput if-pbl 2015/01/18/qiniu.mp4 /Users/jemy/Documents/qiniu.mp4 http://up.qiniu.com
```

输出:
```
[Block 5=>93.75%], [Block 6=>93.75%], [Block 7=>70.31%], [Block 6=>25.00%]
Put file /Users/jemy/Documents/qiniu.mp4 => if-pbl : 2015/01/18/qiniu.mp4 ( lhsawSRA9-0L8b0s-cXmojaMhGqn ) success!
Last time: 6.08 s, Average Speed: 4201.6 KB/s
```