#简介
该命令主要用来检查文件同步过程中是否100%成功。这个命令通过比对本地同步目录的文件列表和七牛云端空间的文件列表(list拉取)来判断本地文件是否全部同步成功。该命令在文件数量较多的情况下，效率不高(由于list接口的限制，单次请求只能获取1000个文件列表)。另外在文件数量较多的情况下，尽量配合文件前缀(Prefix)来使用，以减少list操作的时间。

#格式
```
qshell checkqrsync <DirCacheResultFile> <ListBucketResultFile> <IgnoreLocalDir> [Prefix]
```

#参数
|参数名|描述|可选参数|
|---------------------|------------|-----------|
|DirCacheResultFile|本地同步目录的文件列表，可以通过`dircache`命令获得本地文件列表|N|
|ListBucketResultFile|云端拉取的文件列表，可以通过`listbucket`命令获得云端文件列表|N|
|IgnoreLocalDir|同步过程中是否忽略路径，详解看备注，该参数可以结合`Prefix`使用来命名保存在云端的文件名字。|N|
|Prefix|本地文件存储在云端的名称前缀，该参数默认为空字符串|Y|

备注：
这里需要注意的是，我们可以结合`IgnoreLocalDir`参数和`Prefix`参数来构成本地文件存储在云端的新名字。
比如本地同步路径为：`/Users/jemy/Temp8/demo`，结构如下：

```
.
├── 1.jpg
├── 2.jpg
├── bbb.jpg
├── ccc.jpg
├── demo-x
│   └── xxx.jpg
└── yyy.jpg
```

1.`IgnoreLocalDir=true` && `Prefix=""`，同步结果：

|本地路径|云端文件名|
|----------|--------------|
|1.jpg|1.jpg|
|2.jpg|2.jpg|
|bbb.jpg|bbb.jpg|
|ccc.jpg|ccc.jpg|
|demo-x/xxx.jpg|xxx.jpg|
|yyy.jpg|yyy.jpg|

2.`IgnoreLocalDir=true` && `Prefix="2015/03/25/"`，同步结果：

|本地路径|云端文件名|
|----------|--------------|
|1.jpg|2015/03/25/1.jpg|
|2.jpg|2015/03/25/2.jpg|
|bbb.jpg|2015/03/25/bbb.jpg|
|ccc.jpg|2015/03/25/ccc.jpg|
|demo-x/xxx.jpg|2015/03/25/xxx.jpg|
|yyy.jpg|2015/03/25/yyy.jpg|

3.`IgnoreLocalDir=false` && `Prefix=""`，同步结果：

|本地路径|云端文件名|
|----------|--------------|
|1.jpg|1.jpg|
|2.jpg|2.jpg|
|bbb.jpg|bbb.jpg|
|ccc.jpg|ccc.jpg|
|demo-x/xxx.jpg|demo-x/xxx.jpg|
|yyy.jpg|yyy.jpg|

4.`IgnoreLocalDir=false` && `Prefix="2015/03/25/"`，同步结果：

|本地路径|云端文件名|
|----------|--------------|
|1.jpg|2015/03/25/1.jpg|
|2.jpg|2015/03/25/2.jpg|
|bbb.jpg|2015/03/25/bbb.jpg|
|ccc.jpg|2015/03/25/ccc.jpg|
|demo-x/xxx.jpg|2015/03/25/demo-x/xxx.jpg|
|yyy.jpg|2015/03/25/yyy.jpg|
