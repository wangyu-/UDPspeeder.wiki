这篇文章适用于udp2raw、UDPspeeder和tinyFecVPN。

# 具体类型的ISSUE

### 软件不能正常连通，寻求帮助解决类的Issue

##### 发Issue前先做自我排查

###### 常见情况

绝大多数的不能连通情况，都是因为配置了不规范的iptables造成的。不能正常连通，请清空两端的iptables后重试。清空后记得用iptable-save检查，确保确实是清空了的。清空前请先备份。[彻底清空iptables的方法](https://serverfault.com/questions/200635/linux-iptables-best-way-to-clear-all-rules-leaving-anything-open)。

还有一部分情况是因为你要访问的服务没有bind在0.0.0.0，请用netstat -nlp检查服务器的bind情况。

还有一个情况是，虚拟机的网卡不是桥接模式，或者没有手动指定桥接到的网卡，而是选择了“自动指定桥接到的网卡”；造成虚拟机桥接到了错误的网卡。

###### 其他

排除网路本身的问题，比如可以使用nc/ncat测试本地到服务器的tcp和udp连接（双向）。

仔细阅读README.md，避免低级错误。

###### 反面行为：

“这个iptables我用了好几年，绝对不会有问题；所以不用清空”  (已经发生好几次了，最后还是iptables的问题)

“这个环境kcptun能用，可是UDPspeeder用不了，绝对不是环境的问题”  (同上)

##### 在ISSUE中有效描述自己的环境、命令和遇到的问题

详细描述自己的client和server都是什么机器，普通电脑、VPS、docker、虚拟机或是树莓派、openwrt路由器。

描述自己的client和server的网络情况,电信/网通/移动还是公司内网；如果是VPS的话，说明服务商和机房。

在软件两端加上--log-level 5和--log-position，贴出client和server端的完整命令和log；说明软件的版本。如果用了openvpn之类的需要配置文件的软件，贴出完整配置文件。

贴出client和server端的`ip route` `ifconfig` `iptables-save` `netstat -nlp` `ip rule`的完整输出。

说明自己针对问题做过哪些排查。

###### 提示

你提供的信息越全，别人越容易帮助你。如果你懒得提供详细信息，那也别指望别人愿意帮你了。

根据具体问题，可以省略一些帮助不大的信息。如果你不知道什么信息是有帮助的，那就尽量都提供。

###### 反面行为：

“我全都是按照教程做的，可是就是不好使”, 然而就是不提供任何有价值的信息。

因为不读README.md产生低级错误。比如README.md里面已经明确说了udp2raw只能转发udp，然而还是有人问“为什么我配好了udp2raw却无法转发ssh”。

在别人帮助解决了问题之后半路消失，不关issue也不提供任何反馈。

### 要求实现某个功能的Issue

1. 先用`feature request`标签搜索一下是否有人提过类似的需求，避免重复issue。

2. 不要发`支持windows/mac`一类的feature request，这个后续有计划。

如果你急着用，可以用[这个](https://github.com/wangyu-/udp2raw-tunnel/releases/download/20171108.0/lede-17.01.2-x86_virtual_machine_image.zip) 8mb的虚拟机。

更好的办法是买一个树莓派或者能刷OpenWRT的路由器，把udp2raw/UDPspeeder/tinyFecVPN运行在路由器上，这样只需要一次配置就可以支持 windows/mac/android/ios/游戏主机 等的全部平台。

### 问题类ISSUE

不要提README.md中已经明确说明了的问题。比如“这个软件支持Mac吗”。

# 对于任何ISSUE

欢迎有一定技术基础和动手能力的人交流、讨论、提问；不欢迎伸手党和纯小白。

### 可能导致ISSUE被忽略的行为

1. 提问者在当前ISSUE中(或其他的issue中多次)表现出了严重的基础知识匮乏，提出的问题过于小白。

2. 提问者缺乏自我解决问题的意识，不读README.md，自己不动手、不思考，而是一有问题就抛给别人，在当前ISSUE中(或其他的issue中多次)表现出了明显的伸手党特征。

3. 提问者过于粗心，(在当前的issue或其他的issue中)多次犯严重的低级错误。

4. 提问者缺乏沟通意识，不肯认真描述问题；或者除了抛出问题外，不能/不肯主动提供对解决问题有帮助的信息。

对于1、2，如果情节过于严重，可能会被永久Ban掉提问的权利。

### 其他不受欢迎的行为

1. 在ISSUE被解决之后，删掉了ISSUE中的内容，导致其他遇到类似问题的人无从参考。如果你的文字/图片中不小心夹带了敏感信息，可以编辑掉敏感部分；但是只要你发的内容被人回复了，就不允许完全删掉。否则可能会被永久Ban掉提问的权利。
