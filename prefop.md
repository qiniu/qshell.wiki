#简介
`prefop`命令用来根据`PersistentId`来查询七牛数据处理的结果。
#格式
```
qshell prefop <PersistentId>
```
#参数
|参数名|描述|
|------|---------|
|PersistentId|持久化处理的Id|

#示例
查询`54afb7727823de40689dfaf1`对应的持久化处理结果：
```
qshell prefop 54afb7727823de40689dfaf1
```
得到：
```
Id: 54afb7727823de40689dfaf1
Code: 0
Desc: The fop was completed successfully
InputKey: qiniu_2.mp4
Pipeline: 0.default
Reqid: ffmpeg.-xYAAGehBjims7cT

	Cmd:	avthumb/m3u8/preset/video_1000k
	Code:	0
	Desc:	The fop was completed successfully
	Hash:	Ft9XCgq49XqY3t0idls8XlxA6IUX
	Key:	WkUqcruoMdnxJpAW5L9T5E5YweQ=/FlxV_Yqb1hZIE97-dNDnNmik_-3l
```
