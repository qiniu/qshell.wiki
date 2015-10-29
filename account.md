#简介

`account`命令用来设置当前用户的`AccessKey`和`SecretKey`和机房区域，这对Key主要用在其他的需要授权的命令中，比如`stat`,`delete`,`listbucket`命令中。

#格式

```
qshell account
``` 

打印当前设置的`AccessKey`和`SecretKey`和机房区域`Zone`

```
qshell account <Your AccessKey> <Your SecretKey> <Zone>
``` 

设置当前用户的`AccessKey`和`SecretKey`和机房区域`Zone`

#参数

|参数名|描述|
|--------|--------|
|AccessKey|七牛账号对应的AccessKey [获取](https://portal.qiniu.com/setting/key)|
|SecretKey|七牛账号对应的SecretKey [获取](https://portal.qiniu.com/setting/key)|
|Zone|七牛账号所在的机房，可选值为`aws`,`nb`和`bc`，默认为`nb`|

#示例

1.设置当前用户的AccessKey和SecretKey，默认机房区域`nb`。
```
qshell account ELUs327kxVPJrGCXqWae9yioc0xYZyrIpbM6Wh6x LVzZY2SqOQ_I_kM1n00ygACVBArDvOWtiLkDtKiw
```

2.设置当前用户的AccessKey和SecretKey和机房区域

```
qshell account ELUs327kxVPJrGCXqWae9yioc0xYZyrIpbM6Wh6x LVzZY2SqOQ_I_kM1n00ygACVBArDvOWtiLkDtKiw nb
```

3.输出当前用户设置的AccessKey和SecretKey和机房区域
```
qshell account
```
输出:
```
AccessKey: ELUs327kxVPJrGCXqWae9yioc0xYZyrIpbM6Wh6x SecretKey: LVzZY2SqOQ_I_kM1n00ygACVBArDvOWtiLkDtKiw Zone: nb
```
