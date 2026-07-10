# docker mongodb

1、拉取镜像：docker pull mongo:4.0  
2、启动：docker run -p 27017:27017 -v $PWD/mongodb:/data/db -d mongo:4.0  