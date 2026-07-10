# Nginx 限制连接数和请求数

**限制每秒请求数**  
使用http_limit_req模块，配置如下：  
```
http {    
    limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;  // 触发条件，所有访问ip,每个ip限制每秒10个请求    
    ...
    server  {       
	...
	location  ~ \.php$ {          
	    limit_req zone=one burst=5 nodelay;   //执行的动作,通过zone名字对应       
        }   
    } 
}

```
参数说明：  
$binary_remote_addr  二进制远程地址；  
zone=one:10m    定义zone名字叫one，并为这个zone分配10M内存，用来存储会话（二进制远程地址），1m内存可以保存16000会话；  
rate=10r/s;     限制频率为每秒10个请求；  
burst=5         允许超过频率限制的请求数不多于5个，假设1、2、3、4秒请求为每秒9个，那么第5秒内请求15个是允许的，反之，如果第一秒内请求15个，会将5个请求放到第二秒，第二秒内超过10的请求直接503，类似多秒内平均速率限制；  
nodelay         超过的请求不被延迟处理，设置后15个请求在1秒内处理。  

**限制连接数**  
使用http_limit_conn模块，配置如下：  
```
http {   
    limit_conn_zone $binary_remote_addr zone=addr:10m; //触发条件    
    ...
    server {        
	    ...
	    location /download/ {            
		limit_conn addr  1;    // 限制同一时间内1个连接，超出的连接返回
		503
	    }   
    }
}

```
设置白名单：  
```
geo $whiteiplist  {   
    default 1;     
    10.11.15.161 0;
}
map $whiteiplist $limit {
    1 $binary_remote_addr;
    0 "";
}
limit_req_zone $limit zone=one:10m rate=10r/s;
limit_conn_zone $limit zone=addr:10m;

```
**说明：**  
geo模块定义了一个默认值是1的变量whiteiplist，当在ip在白名单中，变量whiteiplist的值为0，反之为1；  
如果在白名单中--> whiteiplist=0 --> $limit="" --> 不会存储到10m的会话状态（one或者addr）中 --> 请求不受限制；  
反之，不在白名单中 --> whiteiplist=1 --> $limit=$binary_remote_addr --> 存储进10m的会话状态中 --> 请求受到限制。  

