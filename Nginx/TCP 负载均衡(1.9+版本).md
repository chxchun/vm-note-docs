# TCP 负载均衡(1.9+版本)

```
#添加与http节点同级的stream节点
stream {
    upstream stream_backend {
        server backend1.example.com:12344 weight=5;
        server backend2.example.com:12345 max_fail=2 fail_timeout=30s;
        server backend3.example.com:12346 max_conns =3;
    }  
    server {
        listen 8080;
        proxy_connect_timeout 1s;
        proxy_timeout 3s;
        proxy_pass stream_backend;     
    }
｝

```
参考：[https://nginx.org/en/docs/stream/ngx_stream_core_module.html](https://nginx.org/en/docs/stream/ngx_stream_core_module.html)  
