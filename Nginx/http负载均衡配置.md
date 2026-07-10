# http负载均衡配置

```
http {
    #upstream
    upstream myproject {
        server 127.0.0.1:8000 weight=3;
        server 127.0.0.1:8001;
        server 127.0.0.1:8002;
        server 192.168.1.88:80　weight=5;
    }
    #server
    server {
        listen 80;
        server_name www.domain.com;
        location / {
            proxy_pass http://myproject;
            proxy_set_header Host $host; 
            proxy_set_header X-Real-IP $remote_addr; 
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}


```
