#### UDPspeeder + OpenVPN加速任何流量，也适用于其他VPN
![image0](https://github.com/wangyu-/UDPspeeder/blob/master/images/Capture2.PNG)

可以和BBR/锐速叠加，不过BBR/锐速部署在VPS上只对本地和VPS间的流量有效，对本地和第三方服务器间的流量无效。

需要在服务端开启ipforward和NAT。在客户端改路由表（可以手动修改，也可以由OpenVPN的redirect-gateway选项自动加好）。

Linux具体配置: [UDPspeeder + openvpn config guide](https://github.com/wangyu-/UDPspeeder/wiki/UDPspeeder-openvpn-config-guide).

Windows具体配置: [win10系统UDPspeeder+OpenVPN的完整设置](https://github.com/wangyu-/UDPspeeder/wiki/win10系统UDPspeeder-OpenVPN的完整设置)

如果UDPspeeder + OpenVPN对你来说显得太麻烦了，你可以尝试一下tinyfecVPN,一个集成了UDPspeeder功能的VPN:

https://github.com/wangyu-/tinyfecVPN/
