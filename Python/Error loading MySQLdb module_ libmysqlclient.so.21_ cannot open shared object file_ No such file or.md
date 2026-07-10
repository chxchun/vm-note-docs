# Error loading MySQLdb module: libmysqlclient.so.21: cannot open shared object file: No such file or

原因1：未安装 libmysqlclient-dev  
解决：  
1、centos系统：yum install mysql-devel   
 2、Debian/Ubuntu：sudo install  libmysqlclient-dev   