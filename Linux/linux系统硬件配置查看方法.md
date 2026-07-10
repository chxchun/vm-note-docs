# linux系统硬件配置查看方法

**一、查看cpu**  
more /proc/cpuinfo | grep "model name"  
grep "model name" /proc/cpuinfo  
如果觉得需要看的更加舒服  
grep "model name" /proc/cpuinfo | cut -f2 -d:  
   
**二、查看内存**  
grep MemTotal /proc/meminfo  
grep MemTotal /proc/meminfo | cut -f2 -d:  
free -m |grep "Mem" | awk '{print $2}'  

**三、查看cpu是32位还是64位**  
查看CPU位数(32 or 64)  
getconf LONG_BIT  

**四、查看当前linux的版本**  
more /etc/redhat-release  
cat /etc/redhat-release  

**五、查看内核版本**  
uname -r  
uname -a  
   
**六、查看当前时间**  
date  
上面已经介绍如何同步时间了  

**七、查看硬盘和分区**  
df -h  
fdisk -l  
也可以查看分区  
du -sh  
可以看到全部占用的空间  
du /etc -sh  
可以看到这个目录的大小  

**八、查看安装的软件包**  
查看系统安装的时候装的软件包  
cat -n /root/install.log  
more /root/install.log | wc -l  
查看现在已经安装了那些软件包  
rpm -qa  
rpm -qa | wc -l  
yum list installed | wc -l  
   
**九、查看键盘布局**  
cat /etc/sysconfig/keyboard  
cat /etc/sysconfig/keyboard | grep KEYTABLE | cut -f2 -d=  

**十、查看selinux情况**  
sestatus  
sestatus | cut -f2 -d:  
cat /etc/sysconfig/selinux  

**十一、查看ip，mac地址**  
在ifcfg-eth0 文件里你可以看到mac，网关等信息。  
ifconfig  
cat /etc/sysconfig/network-scripts/ifcfg-eth0 | grep IPADDR  
cat /etc/sysconfig/network-scripts/ifcfg-eth0 | grep IPADDR | cut -f2 -d=  
ifconfig eth0 |grep "inet addr:" |awk '{print $2}'|cut -c 6-  
ifconfig   | grep 'inet addr:'| grep -v '127.0.0.1' | cut -d: -f2 | awk '{ print $1}'  
查看网关  
cat /etc/sysconfig/network  
查看dns  
cat /etc/resolv.conf  

**十二、查看默认语言**  
echo $LANG $LANGUAGE  
cat /etc/sysconfig/i18n  

**十三、查看所属时区和是否使用UTC时间**  
cat /etc/sysconfig/clock  

**十四、查看主机名**  
hostname  
cat /etc/sysconfig/network  
修改主机名就是修改这个文件，同时最好也把host文件也修改。  
查看pci信息    lspci  
查看硬盘信息  df -lh  
curl --head www.163.com               查看163.com的服务器环境  
uptime              查看开机时间多长  
ifconfig eth0 up    启用网卡eth0  

/etc/initd/network restart 重启网络服务  