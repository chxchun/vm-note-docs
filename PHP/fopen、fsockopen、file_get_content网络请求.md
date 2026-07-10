# fopen、fsockopen、file_get_content网络请求

**fopen get请求**  
```php
$url = "http://localhost/home";
$fp = fopen($url, "r");
stream_get_meta_data($fp);
$response = "";
while (!feof($fp)) {
     $response .= fgets($fp, 1024);
}
fclose($fp);
var_export($response);

```

**fsockopen post请求**  
```php
$data       = http_build_query(["value" => "test", "name" => "fsockopen"]);
$urlInfo    = parse_url("http://localhost/api/test");
$httpHeader = "POST " . $urlInfo["path"] . " HTTP/1.0\r\n";
$httpHeader .= "Host:" . $urlInfo["host"] . "\r\n";
$httpHeader .= "Content-Type:application/x-www-form-urlencoded\r\n";
$httpHeader .= "Content-Length:" . strlen($data) . "\r\n";
$httpHeader .= "Connection:close\r\n\r\n";
$httpHeader .= $data;

$fd = fsockopen($urlInfo["host"], $urlInfo["port"] ?? 80);
fwrite($fd, $httpHeader);
$response = "";
while (!feof($fd)) {
	$response .= fread($fd, 1024);
}
fclose($fd);
var_export($response);

```
**file_get_contents post请求**  
```php
$data       = http_build_query(["value" => "test", "name" => "fsockopen"]);
$url        = "http://localhost/api/test";
$httpHeader = "Content-Type:application/x-www-form-urlencoded\r\n";
$httpHeader .= "Content-Length:" . strlen($data) . "\r\n";
$context    = stream_context_create([
	"http" => [
		"method"  => "POST",
		"header"  => $httpHeader,
		"content" => $data,
	],
]);
var_export(file_get_contents($url, false, $context));

```


