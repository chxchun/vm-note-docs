# windows 下安装启动

1、官网下载：[https://www.mongodb.com/](https://www.mongodb.com/)  
2、安装启动可能遇到问题   
     问题：计算机丢失 api-ms-crt-runtime-l1-1-0.dll；  
     原因：官方最新版需要 VC++2015 RC x64的支持 否则报错；  
     解决：下载安装 VC++2015 RC x64，下载地址：[https://www.microsoft.com/zh-cn/download/confirmation.aspx?id=48145](https://www.microsoft.com/zh-cn/download/confirmation.aspx?id=48145)  
3、普通启动：  
     到安装的目录的bin目录中执行 mongod.exe --dbpath=D:\MongoDB\data  
4、作为服务器启动：  
     安装：mongod.exe --dbpath=D:\MongoDB\data --logpath=D:\MongoDB\logs\mongodb.log --logappend --install  
     启动：net start MongoDB  