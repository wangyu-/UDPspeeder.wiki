这里演示在koolshare版梅林固件上用UDPspeeder和udp2raw串联、加速游戏的完整设置

# VPS端配置
```
./speederv2_amd64 -s -l0.0.0.0:4096 -r127.0.0.1:8000   -k "passwd" --mode 0 -f2:4 -q1
./udp2raw_amd64 -s -l0.0.0.0:4097 -r 127.0.0.1:4096  -a -k "passwd" --raw-mode faketcp
```

# 路由器端配置

![](https://raw.githubusercontent.com/wangyu-/UDPspeeder/master/images/cn/merlin1.jpg)
![](https://raw.githubusercontent.com/wangyu-/UDPspeeder/master/images/cn/merlin2.jpg)

注意：必须在路由器端开启游戏模式。