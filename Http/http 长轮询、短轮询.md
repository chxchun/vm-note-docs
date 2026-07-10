# http 长轮询、短轮询

**一、概念**  
长轮询：服务器收到请求后，数据/状态未发生改变则等到数据状态改变或者超时才响应给客户端；  
短轮询：服务器收到请求后，数据/状态无论是否发生改变立马响应给客户端。  

**二、例子**  
**polling.php**  
```php
$i = 0;
if ($_POST['type'] == 'longPolling') {
    while (true) {
        if ($i == 30) {
            echo 'long polling done';
            break;
        }
        sleep(1);
        $i++;
    }
} else {
    $rand = rand(2, 7);
    while (true) {
        if ($i == $rand) {
            echo 'short polling done';
            break;
        }
        sleep(1);
        $i++;
    }
}
exit;
```
**html**  
```html
<html>
    <script src="http://libs.baidu.com/jquery/2.0.0/jquery.min.js"></script>
    <script>
        $(function () {
          longPolling();
          shortPolling();
        });

        let longCounter = 0;
        function longPolling() {
          $.ajax({
            url: 'polling.php?long=1',
            type: 'post',
            dataType: 'text',
            data: {type: 'longPolling'},
            timeout: 35000,
            success: function (data) {
              longCounter++;
              document.write(data + ' ' + longCounter + '</br>');
              if (longCounter < 100) {
                longPolling();
              }
            },
            error: function () {
              longPolling();
            }
          })
        }

        let shortCounter = 0;
        function shortPolling() {
          $.ajax({
            url: 'polling.php?short=1',
            type: 'post',
            dataType: 'text',
            data: {type: 'shortPolling'},
            timeout: 5000,
            success: function (data) {
              shortCounter++;
              document.write(data + ' ' + shortCounter + '</br>');
              if (shortCounter < 100) {
                shortPolling();
              }
            },
            error: function (data) {
              document.write('shortPolling ' + data.statusText + '</br>');
              shortPolling();
            }
          })
        }
    </script>
</html>
```

