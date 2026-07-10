# php获得指定时间的当前，下一个，上一个星期几

```php
echo date('Y-m-d',strtotime('this monday',strtotime('2018-08-01'))) . PHP_EOL;
echo date('Y-m-d',strtotime('next monday',strtotime('2018-08-01'))) . PHP_EOL;
echo date('Y-m-d',strtotime('last monday',strtotime('2018-08-01'))) . PHP_EOL;

```
