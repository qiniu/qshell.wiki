#简介
`cdnwho`指令可以根据指定IP获取对应的CDN厂商相关信息，可以在域名被怀疑劫持的时候用来诊断问题。

#格式
```
qshell cdnwho <Ip>
```
#参数

|参数名|描述|
|-----|-----|
|Ip|域名解析到的IP|

#示例

```
$ dig if-pbl.qiniudn.com +short
wsall.qiniu.dn.wscdns.com.
qiniu.xdwscache.m.cdn30.com.
61.153.56.182
222.184.34.55

$ qshell cdnwho 61.153.56.182
t112.china.line.qiniudns.com
wsall.qiniu.oversea.wscdns.com
t001.china.line.qiniudns.com
wsall.qiniu.dn.wscdns.com
wsall.qiniu.dnf.wscdns.com
tiny5.china.line.qiniudns.com
t202.china.line.qiniudns.com
t101.china.line.qiniudns.com
tiny.china.line.qiniudns.com
wsall.qiniu.ot.wscdns.com
t109.china.line.qiniudns.com
t111.china.line.qiniudns.com
wangsu
61.153.56.182
```
 