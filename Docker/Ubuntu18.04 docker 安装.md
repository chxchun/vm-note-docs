# Ubuntu18.04 docker 安装

1、添加apt source list  
    在文件 /etc/apt/sources.list.d/docker.list 添加 deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable  

2、添加密钥  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -  

3、安装 sudo install docker-ce  