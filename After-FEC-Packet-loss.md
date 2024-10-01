## background
be sure you read this [mode-0-vs-mode-1](https://github.com/wangyu-/UDPspeeder/wiki/mode-0-vs-mode-1)
## mode 0
**f0(n,m,p)**, a helper function for calculation; assume network packet loss is `p` uniformly, and you are sending `n` packets,  the chance of `>=m` packets arrives out of `n`:

<img width="272" alt="image" src="https://github.com/user-attachments/assets/d248778c-4167-4b2a-9a57-46c346643088">

**f(x,y,p)**, the after-fec packet loss; assume network packet loss is `p` uniformly, and for each `x` orignal packets you send `y` redundant packets,  the change of `>=y` packet get lost:

`f(x,y,p) = 1 - f0(x+y,y,p)`

#### example of above formular

f(20,10,10%)=0.0089% means if -f20:10 is used, if the real-packet-loss is 10%, then the after-fec-packet-loss will be 0.0089%

## mode 1

Assumption is still: network packet loss is `p` uniformly, and for each `x` orignal packets you send `y` redundant packets.

**g(x,y,p)**, the after-fec packet loss for mode 1; a given packet itself is lost, and we also lost `>=y-1` packets from the rest `x+y-1` packets:

`g(x,y,p) =  p * (1 - f0(x+y-1,y-1,p))`

#### Notes:
after-fec packet loss of mode 1 is stricting better than both:
1. orignal packet loss
2. mode 0's after-fec packet loss

(assuming packet loss `p` is fixed and uniform)

