This Issue Guide applies to udp2raw/UDPspeeder/tinyfecVPN

## For connection issues
#### Before posting a connection issue
1. Fully clear your iptables rules and re-try
2. Make sure your service binds at `0.0.0.0`
3. If you are using a virtual machine, make sure your network card of virtual machine runs at **bridged mode**.

#### Posting a connection issue
Its suggested to provide the following information:
1. Full parameters of udp2raw/UDPspeeder/tinyfecVPN
2. Log of udp2raw/UDPspeeder/tinyfecVPN
3. Full output of `ip route` `ifconfig` `iptables-save` `netstat -nlp` `ip rule`

## For other issues
You can post directly.