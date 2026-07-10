# Linux 虚拟机虚拟存储空间不足，扩展存储空间

当前情况，分配20G，只剩5.3G，想再分配20G  
![image.png](../static/uploads/2022-10-27-cdd1ittql1nr5c41qq10.png)  
1、虚拟机管理界面：管理 -》 虚拟介质管理，将分配空间加到40G  
![image.png](../static/uploads/2022-10-27-cdd1j4tql1nr5c41qq1g.png)  
2、登录系统，运行 df -h | grep sda 查看，虚拟空间分配了，系统实际未分配  
![image.png](../static/uploads/2022-10-27-cdd1jb5ql1nr5c41qq20.png)  
3、使用 sudo fdisk -l /dev/sda 查看，实际大小已是40G  
![image.png](../static/uploads/2022-10-27-cdd1jftql1nr5c41qq2g.png)  
**特别注意：**  
如出现图中GPT PMBR size mismatch (41943039 != 83886079) will be corrected by w(rite)字样，是由于对虚拟机扩容时候  ，linux系统没有对其磁盘信息进行更新，导致了磁盘实际容量和linux系统容量不一致  
解决方法：  
1、sudo parted -l  
2、输入 Fix    
![image.png](../static/uploads/2022-10-27-cdd1jstql1nr5c41qq30.png)  
4、分区，sudo fdisk /dev/sda，按提示操作  
![image.png](../static/uploads/2022-10-27-cdd1k5dql1nr5c41qq3g.png)  
5、格式化新建的分区，sudo mkfs -t ext4 /dev/sda3  
![image.png](../static/uploads/2022-10-27-cdd1kelql1nr5c41qq40.png)  
6、挂载分区  
（1）使用命令 lsblk -f | grep ext4，查看uuid   
![image.png](../static/uploads/2022-10-27-cdd1kjtql1nr5c41qq4g.png)  
（2）sudo vim /etc/fstab 编辑 /etc/fstab，使用上一步uuid将分区自动挂载到指定位置，如 /home/sda3  
![image.png](../static/uploads/2022-10-27-cdd1kodql1nr5c41qq50.png)  
 7、重启，空间扩展成功  
![image.png](../static/uploads/2022-10-27-cdd1kstql1nr5c41qq5g.png)  