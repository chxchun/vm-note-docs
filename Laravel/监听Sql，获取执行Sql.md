# 监听Sql，获取执行Sql

**方法一、注册 Illuminate\Database\Events\QueryExecuted 事件并添加Listener**  
1、EventServiceProvider注册事件  
```php
protected $listen = array(
    'App\Events\SomeEvent' => array(
        'App\Listeners\EventListener',
    ),
    'Illuminate\Database\Events\QueryExecuted' => [
        'App\Listeners\QueryListener',
    ],
);
```
2、app\Listeners下添加QueryListener  
```php
namespace App\Listeners;

use Illuminate\Database\Events\QueryExecuted;

class QueryListener
{
    /**
     * Create the event listener.
     *
     * @return void
     */
    public function __construct()
    {
        //
    }

    /**
     * Handle the event.
     *
     * @param  QueryExecuted  $event
     * @return void
     */
    public function handle(QueryExecuted $event)
    {
        $bindings = $event->bindings;
        $sql = $event->sql;
        foreach ($bindings as $replace) {
            $value = is_numeric($replace) ? $replace : "'". $replace . "'";
            $sql   = preg_replace('/\?/', $value, $sql, 1);
        }
        $text = '【' . request()->getPathInfo() . '】SQL：' . $sql . '  | Time Consuming：' . $event->time . 'ms' . PHP_EOL;
        $logFileName = storage_path() . DIRECTORY_SEPARATOR . 'logs' . DIRECTORY_SEPARATOR . 'query-' . date('Y-m-d') . '.log';
        file_put_contents($logFileName, $text, FILE_APPEND);
    }
}
```

方法二、直接使用DB::listen  
在app\Providers某个ServiceProvider中的boot（eg：AppServiceProvider.php）添加代码：  
```php
public function boot()
{
    \DB::listen(function($query) {
        $bindings = $query->bindings;
        $sql = $query->sql;
        foreach ($bindings as $replace){
            $value = is_numeric($replace) ? $replace : "'".$replace."'";
            $sql = preg_replace('/\?/', $value, $sql, 1);
        }
        try {
            $logFileName = storage_path() . DIRECTORY_SEPARATOR . 'logs' . DIRECTORY_SEPARATOR . 'query-' . date('Y-m-d') . '.log';
            $text = '【' . request()->getPathInfo() . '】SQL：' . $sql . '  | Time Consuming：' . $query->time . 'ms' . PHP_EOL;
            file_put_contents($logFileName, $text, FILE_APPEND);
        } catch (\Exception $exception) {
        }
    });
    parent::boot();
}
```


