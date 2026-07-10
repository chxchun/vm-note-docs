# 网络 NAT方式，ssh登陆不上问题

1、vbox控制面板：设置-》网络-》高级-》端口转发，设置端口转发规则  
![image.png](../static/uploads/2022-10-27-cdcvc3lql1nsconndba0.png)  
2、登陆：ssh username@127.0.0.1 -p 12222  
3、若出现主机ping不通虚拟机情况，可打开网络设置按下图4个步骤设置虚拟网卡为指定ip  
![image.png](../static/uploads/2022-10-27-cdcvc9dql1nsconndbag.png)  