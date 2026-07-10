# ssh登陆过期解决

加上参数： -o ServerAliveInterval=60  
表明60秒向服务器发心跳  
登陆：ssh -o ServerAliveInterval=60 root@192.168.1.85  