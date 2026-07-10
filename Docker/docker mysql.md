# docker mysql

1、拉取镜像：docker pull mysql:5.7  

2、启动：docker run -p 3306:3306 --name mymysql -v $PWD/conf:/etc/mysql/conf.d -v $PWD/logs:/logs -v $PWD/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -d mysql:5.7  

3、命令说明：  

-p 3306:3306：将容器的3306端口映射到主机的3306端口  
-v /opt/docker_v/mysql/conf:/etc/mysql/conf.d：将主机/opt/docker_v/mysql/conf目录挂载到容器的/etc/mysql/conf.d  
-e MYSQL_ROOT_PASSWORD=123456：初始化root用户的密码  