# PHP 使用redis实现限流

### 一、计数器限流  

  计数器限流，即设定时间内（eg：60s）请求达到设定阈值后拒绝新的请求。  
```php
<?php
$lua = "
    -- 基于redis String 计数器限流lua脚本
    -- KEYS[1] 限制的标识,即redis key
    -- ARGV[1] 窗口大小（s）
    -- ARGV[2] 流量阈值（请求次数）
            
    local count = redis.call('INCR', KEYS[1])
    if count > tonumber(ARGV[2]) then
        return 0
    elseif count == 1 then
        redis.call('EXPIRE', KEYS[1], ARGV[1])
    end
    return 1
";
// 5秒内限请求次数2次，超过则ret=0
$ret = $redis->eval($lua, 1, 'count_limit_key', 5, 2);
```

### 二、滑动窗口限流  

原理：  
    利用redis有序集合个性，将每个请求标志（uuid）作为集合member，当前请求时间（精确到毫秒，支持浮点数）作为score；  
1、每次先请求将滑动窗口外（当前时间-窗口大小）的记录清除  
2、然后将当前请求加入到集合中，  
3、再使用ZCARD获取当前集合数量若大于设置的阈值则值返回0，并删除当前请求  

```php
$lua = "
    -- 基于redis有序集合滑动窗口限流
    -- KEYS[1] 限制的标识
    -- ARGV[1] 窗口大小（s）
    -- ARGV[2] 流量阈值（请求次数）
    -- ARGV[3] 当前请求时间戳（毫秒）
    -- ARGV[4] 当前请求标志（uuid）
            
    -- 获取窗口开始时间（毫秒）
    local windowStart = tonumber(ARGV[3]) - tonumber(ARGV[1]) * 1000
    -- 清除窗口之前的操作
    redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, windowStart)
    -- 添加当前请求
    redis.call('ZADD', KEYS[1], ARGV[3], ARGV[4])
    -- 获取窗口当前数量
    local count = redis.call('ZCARD', KEYS[1])

    -- 数量超过阈值返回0，并删除当前请求
    if count > tonumber(ARGV[2]) then
        redis.call('ZREM', KEYS[1], ARGV[4])
        return 0
    else
        return 1
    end
";
// 2秒内限请求次数10次
$ret = $redis->eval($lua, 1, 'req_limit_key', 2, 10, microtime(true) * 1000, uniqid());

```

