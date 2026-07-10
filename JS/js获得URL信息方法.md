# js获得URL信息方法


window.location  

属性           描述  

hash           设置或获取 href 属性中在井号“#”后面的分段。  

host           设置或获取 location 或 URL 的 hostname 和 port 号码。  

hostname     设置或获取 location 或 URL 的主机名称部分。  

href           设置或获取整个 URL 为字符串。  

pathname      设置或获取对象指定的文件名或路径。  

port           设置或获取与 URL 关联的端口号码。  

protocol      设置或获取 URL 的协议部分。  

search           设置或获取 href 属性中跟在问号后面的部分。  


如:当前URL：http://www.baidu.com?param=2  

则ret = window.location.search; //ret = '?param=2'  
