这里演示在koolshare版梅林固件上用UDPspeeder和udp2raw串联、加速游戏的完整设置

## VPS端配置
需要把8000改成你自己的$端口
```
./speederv2_amd64 -s -l0.0.0.0:4096 -r127.0.0.1:8000   -k "passwd" --mode 0 -f2:4 --timeout 0           
./udp2raw_amd64 -s -l0.0.0.0:4097 -r 127.0.0.1:4096  -a -k "passwd" --raw-mode faketcp
```
需要同时运行2条命令，具体方法可以google一下screen/tmux/nohup中任意一个的使用方式。

如果你实在不明白，可以开2个ssh，同时运行2条命令，并且不要关闭ssh窗口。

## 路由器端配置

![](https://raw.githubusercontent.com/wangyu-/UDPspeeder/master/images/cn/merlin1.jpg)
![](https://raw.githubusercontent.com/wangyu-/UDPspeeder/master/images/cn/merlin3.jpg)

另外，必须在路由器端开启游戏模式，才能使用UDPspeeder和udp2raw。

## 其他说明

经过这样设置以后，你已经成功开启了UDP加速。

而你玩的游戏，可能用的是TCP连接也可能用的是UDP连接，也可能是两者同时使用。

如果你需要加速TCP，请另行配置KCP加速。

## 调整参数

这个教程里的参数 `-f2:4 --timeout 0`是给游戏用的，如果你有其他需求，可以自行调整参数：

https://github.com/wangyu-/UDPspeeder/wiki/推荐设置
