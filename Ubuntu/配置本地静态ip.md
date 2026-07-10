# 配置本地静态ip

1.sudo vim /etc/network/interfaces  
2.追加以下内容  
#em1为网卡名，通过ifconfig可以知道  
auto em1  
iface em1 inet static  
#静态ip  
    address 192.168.1.136   
#子网掩码  
    netmask 255.255.255.0  
#广播地址  
    broadcast 192.168.1.255  
#网关  
    gateway 192.168.1.1  
#dns-* options are implemented by the resolvconf package, if installed，dns配置和路由器的dns一样  
    dns-nameservers 192.168.1.1  