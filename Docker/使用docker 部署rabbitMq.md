# 使用docker 部署rabbitMq

参考：[https://www.cnblogs.com/vipstone/p/9362388.html](https://www.cnblogs.com/vipstone/p/9362388.html)   

1、docker pull rabbitmq:3.7.15-management  
    未安装docker 则先安装 sudo install docker  
    后面-management是表示保护网页控制台版的   

2、启动  
    docker run -d --hostname localhost --name myrabbit -p 15672:15672 -p 5672:5672 rabbitmq:3.7.15-management  
    docker ps  查看启动情况  
      
参数说明：  
-d 后台进程运行  
hostname RabbitMQ主机名称  
name 容器名称  
-p port:port 本地端口:容器端口  
-p 15672:15672 http访问端口  
-p 5672:5672 amqp访问端口  


3、附Docker常用命令  
     容器停止：docker stop 容器名称  
     启动容器：docker start 容器名称  
     删除容器：docker rm 容器名称  
     删除镜像：docker rmi 镜像名称  
     查看运行的所有容器：docker ps  
     查看所有容器：docker ps -a  
     容器复制文件到物理机：docker cp 容器名称:容器目录 物理机目录  
     物理机复制文件到容器：docker cp 物理机目录 容器名称:容器目录  