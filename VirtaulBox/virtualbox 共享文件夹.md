# virtualbox 共享文件夹

1、设置 -》安装增强功能  
    若出现类似错误：Could not mount the media/drive 'D:\VirtualBox\VBoxGuestAdditions.iso' (VERR_PDM_MEDIA_LOCKED)，说明可能已经安装了，此时到 设置 -》分配光驱看看有没有名为 VBoxGuestAdditions.iso的光驱，有则选上  
![image.png](../static/uploads/2022-10-27-cdcvb0lql1nsconndb9g.png)  
2、挂在光驱：sudo mount /dev/cdrom /mnt  
3、cd /mnt/ & ./VBoxLinuxAdditions.run  
4、以上三步安装完了增强功能，然后就可以设置共享了，步骤：设置 -》 共享文件夹 ............(自行添加就行了)  
5、挂载：sudo mount -t vboxsf work /var/www/work，其中work为共享文件夹名称，/var/www/work为挂载点  

**vbox6.1+自动挂载无权限问题**  
问题：vbox6.1设置了自动挂载且开机后能成功挂载，但当前登录用户无权限，网站也无权限。  
![image.png](../static/uploads/2023-01-31-cfc6pdlql1nuk5jq89gg.png)  
解决：  
1、查看挂载的目录权限，共享文件夹挂载的目录属于vboxsf组，chown试图更改无效  
![image.png](../static/uploads/2023-01-31-cfc6r8lql1nuk5jq89h0.png)  
2、解决方法为将当前用户、nginx+php-fpm用户(www-data)追加用户组vboxsf  
```no
//当前用户
sudo usermod -aG group $(whoami)

//nginx+php-fpm用户(www-data)
sudo usermod -aG group www-data
```
结果：  
查看当前用户  
![image.png](../static/uploads/2023-01-31-cfc6v6tql1nuk5jq89hg.png)  
查看nginx+php-fpm用户(www-data)  
![image.png](../static/uploads/2023-01-31-cfc6vltql1nuk5jq89i0.png)  