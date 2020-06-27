如果pihole安装过程中出现这个错误，一般出现在vps提供的系统上。

`nano /etc/resolv.conf`    
修改一个能正常使用的dns地址

`apt install selinux-utils`    
然后重新运行de_GWD安装脚本。