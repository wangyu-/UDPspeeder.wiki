这里演示在koolshare版梅林固件上用UDPspeeder和udp2raw串联、加速游戏的完整设置

## VPS端配置
```
./speederv2_amd64 -s -l0.0.0.0:4096 -r127.0.0.1:8000   -k "passwd" --mode 0 -f2:4 -q1
./udp2raw_amd64 -s -l0.0.0.0:4097 -r 127.0.0.1:4096  -a -k "passwd" --raw-mode faketcp
```

需要同时运行2条命令，具体方法可以google一下screen/tmux/nohup中任意一个的使用方式。

如果你实在不明白，可以开2个ssh，同时运行2条命令，并且不要关闭ssh串口。

## 路由器端配置

![](https://raw.githubusercontent.com/wangyu-/UDPspeeder/master/images/cn/merlin1.jpg)
![](https://raw.githubusercontent.com/wangyu-/UDPspeeder/master/images/cn/merlin2.jpg)

另外，必须在路由器端开启游戏模式，才能使用UDPspeeder和udp2raw。


## 其他说明

经过这样设置以后，你已经成功开启了UDP加速。

但是如果游戏同时用到TCP和UDP，还是有可能卡顿。如果想加速TCP，请自行找资料开启梅林固件的KCP加速。