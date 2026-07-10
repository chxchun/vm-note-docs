# 切换用户出现This account is currently not available 解决

１．查看用户信息       
     cat /etc/passwd | grep 用户名  
２．查看到的用户信息为/usr/sbin/nologin 则将/etc/passwd对应用户修改为/bin/bash  