Debian 9 = stretch

Debian 10 = buster

1. 装依赖组件
```
apt-get install -y xz-utils openssl gawk file
```

2. 查看机子原来ip
```
cat /etc/network/interfaces
```
3. 修改好ip整段丢进终端运行
```
bash <(wget --no-check-certificate -qO- 'https://moeclub.org/attachment/LinuxShell/InstallNET.sh') -d buster -v amd64 -a \
--ip-addr 10.10.10.10 \
--ip-mask 255.255.255.0 \
--ip-gate 10.10.10.1
```
4. 默认密码及改密码

MoeClub.org
```
passwd root
```
