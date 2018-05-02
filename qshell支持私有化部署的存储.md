# 方案

私有化部署的场景下，需要额外使用一个配置文件来指定私有化存储的各个服务的域名，该文件也是一个JSON文件，内容格式如下：

```
{
    "up"  : "http://up-qos.poc.com",
    "api" : "http://api-qos.poc.com",
    "io"  : "http://io-qos.poc.com",
    "rs"  : "http://rs-qos.poc.com",
    "rsf" : "http://rsf-qos.poc.com"
}
```

其中上面各个服务的域名，请设置为对应实际部署的私有化各个服务的域名。把文件名保存为 qos.conf

在使用qshell的时候，额外加上这个文件作为 -f 的参数，然后再正常使用其他命令，例如。

```
$ qshell -f qos.conf account <ak> <sk>
```