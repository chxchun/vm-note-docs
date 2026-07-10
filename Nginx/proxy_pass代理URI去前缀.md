# proxy_pass代理URI去前缀

```
.....
listen 80;
server  localthost;
.....
location /test/ {
    #方法1：后面加 "/"
    #proxy_pass http://www.test.com/;
    #方法2：rewrite
    rewrite ^/test/(.*)$ /$1 break;
    proxy_pass http://www.test.com;
}
......

```
请求 localhost/test/test.php  
将反向代理到  www.test.com/test.php  
