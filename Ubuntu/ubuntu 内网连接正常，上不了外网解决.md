# ubuntu 内网连接正常，上不了外网解决

问题可能出现在配置固定内网ip,dns不对．  
解决：  
1.sudo vim /etc/network/interfaces  
2.将dns-nameservers 后ip改为当前的dns  
3.sudo ifdown networkinterfacename  
4.sudo ifup networkinterfacename  