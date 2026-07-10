# nginx 部署遇到的问题（Url为PATHINFO模式）

发现现象：  
1,\_\_ROOT\_\_ 不正确导致静态文件404;  
2,URL生成不正确导致404(input file specified)。  
解决：  
php.ini 文件修改cgi.fix_pathinfo=1  