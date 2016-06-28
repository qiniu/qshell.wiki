#简介

`fput`命令用来以`multipart/form-data`的表单方式上传一个文件。

#格式

```
qshell fput <Bucket> <Key> <LocalFile> [Overwrite] [MimeType] [UpHost]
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
1.上传本地文件`/Users/jemy/Documents/qiniu.jpg`到空间`if-pbl`里面。

```
$ qshell fput if-pbl qiniu.jpg /Users/jemy/Documents/qiniu.jpg
```
输出：
```
Put file /Users/jemy/Documents/qiniu.jpg => if-pbl : qiniu.jpg ( FgkB8NQwCUZMhhjy5kt_jPXvVTZV ) success!
```

2.上传本地文件`/Users/jemy/Documents/qiniu.jpg`到空间`if-pbl`里面，带前缀`2015/01/18/`，并且指定`MimeType`参数为`image/jpg`

```
$ qshell fput if-pbl 2015/01/18/qiniu.jpg /Users/jemy/Documents/qiniu.jpg image/jpg
```
输出：
```
Put file /Users/jemy/Documents/qiniu.jpg => if-pbl : 2015/01/18/qiniu.jpg ( FgkB8NQwCUZMhhjy5kt_jPXvVTZV ) success!
```

3.上传本地文件`/Users/jemy/Documents/qiniu.mp4`到空间`if-pbl`里面，并且指定指定的上传入口

```
$ qshell fput if-pbl 2015/01/18/qiniu.mp4 /Users/jemy/Documents/qiniu.mp4 http://up.qiniu.com
```

输出：
```
Put file /Users/jemy/Documents/qiniu.mp4 => if-pbl : 2015/01/18/qiniu.mp4 ( lhsawSRA9-0L8b0s-cXmojaMhGqn ) success!
Last time: 8.38 s, Average Speed: 3048.7 KB/s
```

4. 覆盖上传 `qiniu.mp4' 到空间`if-pbl`
```
$ qshell fput if-put 2015/01/18/qiniu.mp4 /Users/jemy/Documents/qiniu.mp4 true
```
输出：
```
Put file /Users/jemy/Documents/qiniu.mp4 => if-pbl : 2015/01/18/qiniu.mp4 ( lhsawSRA9-0L8b0s-cXmojaMhGqn ) success!
Last time: 8.38 s, Average Speed: 3048.7 KB/s
```
