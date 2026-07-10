# composer阿里镜像

[https://developer.aliyun.com/composer](https://developer.aliyun.com/composer)  
### 1、所有项目都会使用该镜像地址：  
    阿里镜像： composer config -g repo.packagist composer https://mirrors.aliyun.com/composer/  

   腾讯镜像：composer config -g repo.packagist composer https://mirrors.cloud.tencent.com/composer/  
### 2、取消配置：  
     composer config -g --unset repos.packagist  
3、仅修改当前工程配置，仅当前工程可使用该镜像地址：  
     composer config repo.packagist composer https://mirrors.aliyun.com/composer/  
### 4、取消配置：  
     composer config --unset repos.packagist  
### 5、清除缓存：  
     composer clear  
### 6、若项目之前已通过其他源安装，则需要更新 composer.lock 文件，执行命令：  
     composer update --lock  