# php curl的使用

```php
/**
 * 获得web数据
 * @param string $url 获取的url
 * @param string $type curl类型，默认为get,
 * @param array $data 提交的数据
 * @return mixed array|string
 */
function curlRequest($url, $post = false, $data = [])
{
    $ch = curl_init($url); // 初始化
    $headers = [
        'Content-Type:application/json; charset=UTF-8',
        'Content-Language:zh',
    ];
    curl_setopt($ch, CURLOPT_HTTPHEADER, $headers); // 请求头
    //post方式
    if ($post) {
        curl_setopt($ch, CURLOPT_POST, 1); //post
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($data)); //post参数
    }
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1); //curl_exec()获取的信息以文件流的形式返回，而不是直接输出。
    curl_setopt($ch, CURLOPT_TIMEOUT, 10); //设置请求超时时间
    curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, FALSE); // 不校验证书
    
    $res = curl_exec($ch); //执行请求
    curl_close($ch); //释放curl

    return $res;
}

```
