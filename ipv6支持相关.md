[tinyPortMapper](https://github.com/wangyu-/tinyPortMapper) 已经支持ipv6，udp2raw和UDPspeeder也打算支持。目前的一个困难是，我本地没有ipv6环境，只有2台有ipv6的vps，所以目前我只测试过了tinyPortMapper在linux上的ipv6没问题。

希望在本地有ipv6的朋友帮忙测试一下tinyPortMapper在windows和mac上的ipv6是否能正常工作(在issue里提供反馈)。如果没问题，我会尽快把ipv6支持的代码加到udp2raw和UDPspeeder上。
###### 反馈模板
```
自己的操作系统，网络情况：

windows/mac，电信/联通/移动，通过路由器拨号/直插网线拨号

测试方法和结果：

描述自己是用什么方法测试tinyPortMapper的ipv6的，以及结果。

对应的tinyPortMapper的参数和log：
完整的参数、log。
```


#### UDPspeeder透过ipv6连接的暂时解决方法

虽然UDPspeeder本身还不支持ipv6，你可以用tinyPortMapper建立一个4in6/6in4映射，来达到透过Ipv6连接的目的。udp2raw无法用此方法。