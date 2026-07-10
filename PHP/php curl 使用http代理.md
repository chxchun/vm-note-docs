# php curl 使用http代理

```php
//curl请求中添加这两行
curl_setopt ($ch, CURLOPT_PROXY, "http://121.201.33.4");
curl_setopt($ch, CURLOPT_PROXYPORT, 980); //代理服务器端口
```
