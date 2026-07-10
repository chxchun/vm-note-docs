# PHP session 使用redis

代码入口设置session.save_handler=redis，session.save_path=redis dsn即可  
```php
ini_set("session.save_handler", "redis");
ini_set("session.save_path", "tcp://localhost:6379");

```
