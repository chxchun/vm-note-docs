# mysql_upgrade -u root -p 出现错误

Looking for 'mysql' as: /usr/local/mysql/bin/mysql  
Looking for 'mysqlcheck' as: /usr/local/mysql/bin/mysqlcheck  
Error: Failed while fetching Server version! Could be due to unauthorized access.  

解决方法：  
     chown -R mysql /var/lib/mysql  
再执行即可  