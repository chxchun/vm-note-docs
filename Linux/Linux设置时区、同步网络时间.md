# Linux设置时区、同步网络时间

### 设置时区  
1、tzselect  
按步骤选择即可，比如国内设置依次选择：亚洲（Asia）-》中国（China)-》北京（Beijing）  

2、cp /usr/share/zoneinfo/Asia/Shanghai  /etc/localtime  

### 同步时间  
1、安装ntpdate  
ubuntu：sudo apt install ntpdate  
centos：sudo yum install ntpdate  

2、设置同步服务器  
sudo ntpdate 0.asia.pool.ntp.org   
其他可选择服务器：  
time.nist.gov  
time.nuri.net  
0.asia.pool.ntp.org  
1.asia.pool.ntp.org  
2.asia.pool.ntp.org  
3.asia.pool.ntp.org  

3、同步到硬件，防止重启后还原  
sudo hwclock --systohc  