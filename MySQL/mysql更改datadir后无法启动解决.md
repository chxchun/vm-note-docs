# mysql更改datadir后无法启动解决

将原数据目录复制到新目录，并且更改了权限但是还是启动不了，报错：  
[ERROR] InnoDB: The innodb_system data file 'ibdata1' must be writable  
[ERROR] InnoDB: The innodb_system data file 'ibdata1' must be writable  
[ERROR] InnoDB: Plugin initialization aborted with error Generic error  
[ERROR] Plugin 'InnoDB' init function returned error.  
[ERROR] Plugin 'InnoDB' registration as a STORAGE ENGINE failed.  
[ERROR] Failed to initialize builtin plugins.  
[ERROR] Aborting  

原因可能是apparmor限制了MySQL的datadir  
解决方法：  

1、修改/添加 Allow data dir access  
sudo vim /etc/apparmor.d/usr.sbin.mysqld  
如下图添加了新目录  /home/sda3  
![image.png](../static/uploads/2022-10-31-cdfm3vlql1nr5c41qqa0.png)  

2、重启 apparmor，然后重启mysql就正常了  
sudo /etc/init.d/apparmor restart  