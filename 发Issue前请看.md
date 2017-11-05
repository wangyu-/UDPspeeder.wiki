这篇文章适用于udp2raw、UDPspeeder和tinyFecVPN。

# 软件不能正常连通，寻求帮助解决类的Issue

### 发Issue前先做自我排查

绝大多数的不能连通情况，都是因为配置了不规范的iptables造成的。不能正常连通，请清空两端的iptables后重试。清空后记得用iptable-save检查，确保确实是清空了的。[彻底清空iptables的方法](https://serverfault.com/questions/200635/linux-iptables-best-way-to-clear-all-rules-leaving-anything-open)

还有一部分情况是因为你要访问的服务没有bind在0.0.0.0，请用netstat -nlp检查服务器的bind情况。

还有一个常见的情况是，虚拟机的网卡不是桥接模式，或者没有手动指定桥接到的网卡，而是选择了“自动指定桥接到的网卡”。

仔细阅读readme.md，避免低级错误。

##### 典型反面行为：

`这个iptables我用了好几年，绝对不是iptables的问题`  (已经发生好几次了，最后还是iptables的问题)

`这个环境kcptun能用，可是UDPspeeder用不了，绝对不是环境的问题`  (也发生好几次了，最后发现是iptables或者是bind的问题)

懒得做自我排查，谎报已经排查过了。

### 发ISSUE有效描述自己的环境、命令和遇到的问题

详细描述自己的client和server都是什么机器，普通电脑、VPS、docker、虚拟机或是树莓派、openwrt路由器。

描述自己的client和server的网络情况,电信/网通/移动还是公司内网；如果是VPS的话，描述一下服务商和机房信息。

在软件两端加上--log-level 5和--log-position，贴出client和server端的完整命令和log；如果用了openvpn之类的需要配置文件的软件，贴出完整配置文件。

贴出client和server端的`ip route` `ifconfig` `iptables-save` `netstat -nlp`的完整输出。

你提供的信息越全，别人越容易帮助你。如果你懒得提供详细信息，那也别指望别人愿意帮你了。

##### 典型反面行为：

`我全都是按照教程做的，可是就是不好使`,然而就是不提供任何有价值的信息。

因为不读readme.md产生低级错误。比如`为什么我配好了udp2raw而无法转发ssh`; udp2raw是udp tunnel，怎么能转发ssh。


# 要求实现某个功能的Issue

先用feature request标签搜索一下是否有人提过类似的需求，避免重复issue。

# 其他ISSUE

欢迎有一定技术基础和动手能力的人交流、讨论、提问；不欢迎小白和伸手党。

小白：`我完全看不懂readme.md，请问这个到底应该怎么用` 

伸手党：`readme.md太晦涩难懂，我要在xxx上运行，能不能发一下具体命令`

