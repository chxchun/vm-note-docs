# Laravel Pipeline 原理

1、先看laravel请求使用Pipeline源码  
laravel请求是通过管道处理路由中间件，详见源码（laravel6.0）Illuminate\Foundation\Http\Kernel 134行：  
![image.png](../static/uploads/2022-11-18-cdrftrdql1nuk5jq89f0.png)  
then方法源码：  
![image.png](../static/uploads/2022-11-18-cdrfvrtql1nuk5jq89fg.png)  
主要原理就是通过array_reduce([文档说明](https://www.php.net/manual/zh/function.array-reduce.php))迭代调用中间件;  
\$this->pipes()为through传入的中间件数组；  
\$this->carry()即为array_reduce的回调函数；  
\$this->prepareDestination($destination)，为array_reduce的initial参数：  
![image.png](../static/uploads/2022-11-18-cdrhvjtql1nuk5jq89g0.png)  

2、通过使用array_reduce例子解析其原理  
```php
class Middleware1 {
    public function handle($request, \Closure $next)
    {
        echo 'Middleware1 handle' . PHP_EOL;
        // to do handle request
        array_push($request, static::class);

        return $next($request);
    }
}

class Middleware2 {
    public function handle($request, \Closure $next)
    {
        echo 'Middleware2 handle' . PHP_EOL;
        // to do handle request
        array_push($request, static::class);
        //return $request; 中断执行

        return $next($request);
    }
}

class Middleware3 {
    public function handle($request, \Closure $next)
    {
        echo 'Middleware3 handle' . PHP_EOL;
        // to do handle request
        array_push($request, static::class);

        return $next($request);
    }
}

$middleware = [
    Middleware1::class,
    Middleware2::class,
    Middleware3::class
];
$destination = function ($request) {
    echo 'final handle by destination' . PHP_EOL;
    // to do handle request
    array_push($request, 'destination');

    return $request;
};

$pipeline = array_reduce(array_reverse($middleware), function ($carry, $middle) {
    return function ($request) use ($middle, $carry) {
        return (new $middle)->handle($request, $carry);
    };
}, $destination);

print_r(call_user_func($pipeline, ['before middleware']));
/*输出：
Middleware1 handle
Middleware2 handle
Middleware3 handle
final handle by destination
Array
(
    [0] => before middleware
    [1] => Middleware1
    [2] => Middleware2
    [3] => Middleware3
    [4] => destination
)
 */

/**执行过程拆解**/
// 第一次迭代，$middle=Middleware3，$carry=$destination
$step1 = function ($request) use ($middle, $destination) {
    // $middle=Middleware3
    return (new Middleware3)->handle($request, $destination);
};
// 第二次迭代，$middle=Middleware2，$carry=$step1
// array_reduce callback的$carry参数为上一次迭代的返回值，所以step这里use变成step1，下一步同理
$step2 = function ($request) use ($middle, $step1) {
    // $middle=Middleware2
    return (new Middleware2)->handle($request, $step1);
};
// 第三次迭代，$middle=Middleware1，$carry=$step2
$step3 = function ($request) use ($middle, $step2) {
    // $middle=Middleware1
    return (new Middleware1)->handle($request, $step2);
};
// 迭代结束后，得到$step3即与$pipeline功能相同
print_r(call_user_func($step3, ['before middleware']));
/*输出：
Middleware1 handle
Middleware2 handle
Middleware3 handle
final handle by destination
Array
(
    [0] => before middleware
    [1] => Middleware1
    [2] => Middleware2
    [3] => Middleware3
    [4] => destination
)
 */

```
理解了array_reduce原理，也不难理解Laravel的Pipeline了。  