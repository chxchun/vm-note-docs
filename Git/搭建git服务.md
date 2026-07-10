# 搭建git服务

1、添加用户  
	sudo adduser git  

2、禁止git用户shell登陆  
	vim /etc/passwd   
	找到 git: x:1001:1001:,,,:/home/git:/bin/bash  
	改为 git: x:1001:1001:,,,:/home/git:/usr/bin/git-shell  
	git用户指定的git-shell每次一登录就自动退出。  
	
3、创建仓库  
	创建：sudo git init --bare sample.git  
	权限修改：sudo chown -R git:git sample.git  

4、远程 git clone  