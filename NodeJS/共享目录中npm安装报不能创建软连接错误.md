# 共享目录中npm安装报不能创建软连接错误

解决：  
加上–-no-bin-links  
如：npm install pakage_name –-no-bin-links  