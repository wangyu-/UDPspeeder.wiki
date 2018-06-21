# install build tools

### for linux (debian)
```
sudo apt-get install build-essential
```

### for linux (centos)
```
sudo yum groupinstall 'Development Tools'
```

### for mac
```
brew install gcc
```

### for bsd

```
pkg install lang/gcc49
ln -s /usr/local/bin/g++49 /usr/local/g++
```
### for windows

install `cygwin + gcc` or `msys2+mingw-w32/mingw-w64`

# clone the code
```
git clone https://github.com/wangyu-/UDPspeeder.git
cd UDPspeeder
```
# build
### for linux
```
make
```
### for mac
```
make mac
```
### for freebsd
```
make freebsd
```
### for windows (cygwin)
```
make cygwin
```
### for windows (mingw + msys2)
```
make mingw
```
