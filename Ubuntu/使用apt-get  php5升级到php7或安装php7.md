# 使用apt-get  php5升级到php7或安装php7

１．如果以前安装过PPA的PHP，就可以省掉下面的过程，否则需要安装才可以找得到PHP7的源：  
    sudo add-apt-repository ppa:ondrej/php  
    如果报： add-apt-repository: command not found 则执行 sudo apt-get install software-properties-common  
２．sudo apt-get update  
    安装有php5可选择移除原来的PHP5：  
    sudo apt-get remove --purge php5-fpm php5-cgi php5-mysql php5-curl php5-mcrypt php-pear php5-gd php5-xcache  
    sudo apt-get auto-remove  
３．sudo apt-get install php7.0 php7.0-cli php7.0-fpm php7.0-gd php7.0-json php7.0-mysql php7.0-readline php7.0-xml php7.0-mbstring php7.0-curl  
４.安装后nginx解析php配置：  
```
location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
    fastcgi_index index.php;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    include fastcgi_params;
}
```

５.扩展，详细见：https://launchpad.net/~ondrej/+archive/ubuntu/php  
    对应扩展可使用对应版本如下安装：  
    如：7.0 的mbstring扩展,使用命令：　sudo apt-get install php7.0-mbstring  