#简介
`dircache`用来为指定的本地路径生成一个该路径下面所有的文件的列表。

#格式
```
qshell dircache <DirCacheRootPath> <DirCacheResultFile>
```
#参数
|参数名|描述|
|------|------|
|DirCacheRootPath|本地需要对其做快照的路径，最好是绝对路径，比如`/Users/jemy/Demo1`这样的路径。|
|DirCacheResultFile|快照结果的保存文件，可以是绝对路径或者相对路径，如果指定一个已经存在的文件，那么那个文件会被添加`.old`后缀备份起来，然后仍然使用这个文件名来保存快照结果。注意，同一个文件名只备份一次。后面的备份会覆盖前面的备份。|

#示例
比如，要获取`/Users/jemy/Temp4`目录下面的文件列表，则使用
```
qshell dircache /Users/jemy/Temp4 temp4.list.txt
```
其中`temp4.list.txt`是你保存列表结果的文件。列举的结果以如下格式组织：
```
文件相对于<DirCacheRootPath>的相对路径\t文件大小(单位字节)\t文件上次修改时间(单位100纳秒)
```
比如这样的：
```
rk_video_not_play.mp4	3985210	14206026340000000
rtl1.flv	10342916	14205959890000000
sync_demo/array_enumeration.png	5262899	13953255140000000
sync_demo/demo2.gif	2685960	13966636230000000
sync_demo/golang.png	149366	14010291080000000
```