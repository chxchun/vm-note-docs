# 安装erlang

一.源码安装。  
1、官网连接下载：http://www.erlang.org/downloads或者github：https://github.com/erlang/otp  
2、解压安装(以下erlang改为对应下载的源码包文件名)：  
    tar -xzvf erlang.tar.gz  
    cd erlang  
    ./opt_build autoconf  
    ./configure  
    make  
    make install  
注：编译出错 configure: error: No curses library functions found   
解决：sudo apt-get install libncurses-dev  

二.apt或者deb安装包安装  
源码包资源：https://packages.erlang-solutions.com/erlang/  