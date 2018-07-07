域名解析(gethostbyname系列函数)影响静态编译，所以udp2raw、UDPspeeder release中的binary不带域名解析功能。

如果需要解析域名，请自行用脚本解析：
```
[root@45.66.77.88:~]
$ dig +short g.cn
172.217.161.35
```
或:
```
root@debian9:~/Desktop/UDPspeeder# nslookup g.cn|grep Add |awk '!/#/{printf$2"\n"}'
203.208.41.47
203.208.41.55
203.208.41.56
203.208.41.63
```

###### dig命令安装(debian为例)

```
apt-get install dnsutils
```

### 其他

udp2raw可以编译出带dns解析支持的binary，需要自己编译，参考[这个PR](https://github.com/wangyu-/udp2raw-tunnel/pull/66)，UDPspeeder没有类似功能。