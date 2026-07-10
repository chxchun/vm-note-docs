# fopen、file_get_contents、curl区别

1. **fopen /file_get_contents** 每次请求都会重新做DNS查询，并不对DNS信息进行缓存。但是CURL会自动对DNS信息进行缓存。对同一域名下的网页或者图片的请求只需要一次DNS查询。这大大减少了DNS查询的次数。所以CURL的性能比fopen /file_get_contents 好很多。  
2. **fopen /file_get_contents** 在请求HTTP时，使用的是http_fopen_wrapper，不会keeplive。而curl却可以。这样在多次请求多个链接时，curl效率会好一些。  
3. **fopen / file_get_contents** 函数会受到php.ini文件中allow_url_open选项配置的影响。如果该配置关闭了，则该函数也就失效了。而curl不受该配置的影响。  
4.  **curl** 可以模拟多种请求，例如：POST数据，表单提交等，用户可以按照自己的需求来定制请求。  

