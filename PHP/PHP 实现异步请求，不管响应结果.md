# PHP 实现异步请求，不管响应结果

```php
function httpRequestAsync($url, $type = 'GET', $postData = [])
{
    $parts = parse_url($url);
    $fp    = fsockopen($parts['host'], isset($parts['port']) ? $parts['port'] : 80, $errNo, $errStr, 30);
    if (empty($parts['path'])) {
        $parts['path'] = '/';
    }
    if (isset($parts['query'])) {
        $parts['path'] .= '?' . $parts['query'];
    }

    $header  = "$type " . ($parts['path'] ? $parts['path'] : '/') . " HTTP/1.1\r\n";
    $header .= "Host: " . $parts['host'] . "\r\n";
    $header .= "Content-Type: application/x-www-form-urlencoded; charset=UTF-8\r\n";
    // POST body
    $postString = '';
    if ('POST' == $type && !empty($postData)) {
        if (is_array($postData)) {
            $postParams = [];
            foreach ($postData as $key => $val) {
                if (is_array($val)) {
                    $val = implode(',', $val);
                }
                $postParams[] = $key . '=' . urlencode($val);
            }
            $postString = implode('&', $postParams);
        } else {
            $postString .= $postData;
        }
    }
    $header .= "Content-Length: " . ('POST' == $type ? strlen($postString) : 0) . "\r\n";
    $header .= "Connection: Close\r\n\r\n";
    $content = $header . $postString;

    fwrite($fp, $content);
    // ignore response，注释以下几行，即可实现只发送请求，不关心响应，实现调用时不堵塞在等待请求上
//    $response = '';
//    while (!feof($fp)) {
//        $response .= fread($fp, 1024);
//    }
    fclose($fp);
    // return $response;
}

```
