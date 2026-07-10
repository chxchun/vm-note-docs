# 查看php-fpm当前运行状态

1、打开php-fpm配置文件中的　pm.status_path = /status  
2、nginx sever 配置下加：  
```
location /status{
    fastcgi_pass  unix:/var/run/php/php7.0-fpm.sock;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $fastcgi_script_name;
    #allow x.x.x.x;
    access_log off;
    #deny all;
}

```

