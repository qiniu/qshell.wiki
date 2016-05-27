#简介
`qdownload`可以将七牛空间中的文件同步到本地磁盘中。支持只同步带特定前缀的文件，也支持在本地备份路径不变的情况下的增量同步。
#格式
```
qshell qdownload [<ThreadCount>] <LocalDownloadConfig>
```
#参数

|参数名称|描述|可选参数|取值范围|
|----------|-----------|----------|---------|
|ThreadCount|下载的并发协程数量|Y|1-10，如果不在这个范围内，默认为5|
|LocalDownloadConfig|本地下载的配置文件，内容包括要下载的文件所在空间，文件前缀等信息，具体参考配置文件说明|N||

#配置
`qdownload`功能需要配置文件的支持，配置文件的内容如下：

```
{
	"dest_dir"	:	"<LocalBackupDir>",
	"bucket"	:	"test-bucket",
	"domain"	:	"http://7rf31q.com1.z0.glb.clouddn.com",
	"access_key"	:	"<Your AccessKey>",
	"secret_key"	:	"<Your SecretKey>",
	"is_private"	:	false,
	"prefix"	:	"",
	"suffix"	:	"",
	"referer"	:	"",
        "zone"          :       ""
}
```

|参数名|描述|可选参数|
|--------------|---------------|----------------|
|dest_dir|本地数据备份路径，为全路径|N|
|bucket|空间名称|N|
|domain|空间对应的域名|N|
|access_key|七牛账号对应的AccessKey|N|
|secret_key|七牛账号对应的SecretKey|N|
|is_private|是否是私有空间，取值为`true`或`false`|N|
|prefix|文件的前缀，默认为空|Y|
|suffix|文件的后缀，默认为空|Y|
|referer|如果开启防盗链的话，可能需要添加允许访问的Referer头部|Y|
|zone|空间所在的机房，支持`nb`,`bc`,`aws`，默认`nb`|Y|

#示例
需要同步空间`qdisk`中的所有以`movies/`开头，并以`.mp4`结尾的文件到本地路径`/Users/jemy/Temp7/backup`下面：

配置文件：
```
{
	"dest_dir"	:	"/Users/jemy/Temp7/backup",
	"bucket"	:	"qdisk",
	"domain"	:	"http://7rfgu2.com1.z0.glb.clouddn.com",
	"access_key"	:	"ELUs327kxVPJrGCXqWae9yioc0xYZyrIpbM6Wh6x",
	"secret_key"	:	"LVzZY2SqOQ_I_kM1n00ygACVBArDvOWtiLkDtKip",
	"is_private"	:	false,
	"prefix"	:	"movies/",
	"suffix"	:	".mp4",
	"referer"       :       "http://www.baidu.com"
}
```
运行命令：
```
qshell qdownload 10 qdisk_down.conf
```

**PS**:在Windows系统下面使用的时候，注意`dest_dir`的设置遵循`D:\\jemy\\backup`这种方式。也就是路径里面的`\`要有两个（`\\`）。