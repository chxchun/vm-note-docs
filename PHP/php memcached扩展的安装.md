# php memcached扩展的安装

1.下载，[下载地址](https://pecl.php.net/package/memcached)  
2.安装  
```
tar -zxvf memcache-2.2.7.tgz
cd memcache-2.2.7
/usr/local/php/bin/phpize
./configure –with-php-config=/usr/local/php/bin/php-config 
make && make install

```

安装成功后会有如下类似提示  
Installing shared extensions:     /usr/local/php/lib/php/extensions/no-debug-non-zts-20100525/  

在 /usr/local/php/lib/php/extensions/no-debug-non-zts-20100525/ 该目录下会生成memcache.so  

编辑 php.ini添加如下  

extension = /usr/local/php/lib/php/extensions/no-debug-non-zts-20100525/memcache.so  

重启php-fpm  
