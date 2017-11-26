这里演示用UDPspeeder和udp2raw串联加速OpenVPN，假设本地主机和VPS都是linux系统。



# 连接拓扑图：

`OpenVPN client-->UDPspeeder client-->udp2raw client--------------------------------------------------->udp2raw server-->UDPspeeder server-->OpenVPN server`

# UDPspeeder和udp2raw命令

假设你已经在VPS上配置好了OpenVPN，OpenVPN监听在udp的7777端口。假设VPS的IP是44.55.66.77。

#### 在VPS端执行
```
./udp2raw_amd64 -s -l0.0.0.0:8855    -r 127.0.0.1:7776 -k "passwd" --raw-mode faketcp -a
./speederv2     -s -l127.0.0.1:7776  -r 127.0.0.1:7777 -f20:10 --mode 0
```

#### 在本地linux执行
```
./udp2raw_amd64 -c -l127.0.0.1:8854 -r 45.66.77.88:8855 -k "passwd" --raw-mode faketcp -a
./speederv2     -c -l0.0.0.0:3333 -r 127.0.0.1:8854 -f20:10 --mode 0
```

#### 效果
经过以上配置以，你在本地linux上用OpenVPN client去连127.0.0.1:3333，就可以成功连上了。OpenVPN双向流量都会被udp2raw和UDPspeeder加速。

# OpenVPN的配置文件

OpenVPN的配置可以参考这个文章，这里不再累述：

https://github.com/wangyu-/UDPspeeder/blob/master/doc/udpspeeder_openvpn.md
