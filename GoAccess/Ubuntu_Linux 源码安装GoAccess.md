# Ubuntu/Linux 源码安装GoAccess

下载解压  
wget https://tar.goaccess.io/goaccess-1.4.tar.gz  
tar -xzvf goaccess-1.4.tar.gz  
可到https://goaccess.io/download获取最新版下载  
编译安装  
cd goaccess-1.4  
./configure --enable-utf8 --enable-geoip=legacy  
make  
make install  

报错处理  
（1）configure 报 Missing development files for the GeoIP library  
原因：使用了 --enable-geoip=legacy  
解决：安装GeoIP library，版本信息[https://github.com/maxmind/geoip-api-c/releases](https://github.com/maxmind/geoip-api-c/releases)  
下载安装步骤：  
wget https://github.com/maxmind/geoip-api-c/releases/download/v1.6.12/GeoIP-1.6.12.tar.gz  
tar -xzvf GeoIP-1.6.11.tar.gz  
cd GeoIP-1.6.11  
./configure  
make  
make install  
（2）configure 报 Missing development libraries for ncursesw  
原因：使用了 --enable-utf8  
解决：sudo apt-get install libncursesw5-dev  