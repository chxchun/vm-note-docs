# ngxtop 监控nginx

**一、源码安装**  
1.下载：wget https://github.com/lebinh/ngxtop/archive/master.zip -O ngxtop-master.zip   
2.解压：unzip ngxtop-master.zip   
3.安装：  
    cd ngxtop-master  
    python setup.py install  
    注：报错ImportError: No module named setuptools解决  
    安装setuptools模块：  
    wget https://bootstrap.pypa.io/ez_setup.py -O - | python   
    python setup.py install  
**二、pip安装**  
    pip install ngxtop  