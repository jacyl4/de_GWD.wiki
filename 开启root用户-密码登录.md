1. 新装的deiban 不支持直接以root登录。   需要先以安装时建立的普通用户登录vps。

2. `su`切换到root用户。

3. 输入下面指令生效。
```
sed -i "/PermitRootLogin/c\PermitRootLogin yes"  /etc/ssh/sshd_config
systemctl restart sshd
```