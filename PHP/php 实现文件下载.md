# php 实现文件下载

```php
$filename = './test.pdf';
if (file_exists($filename)) {
    header("Content-type:application/octet-stream");
    $file = basename($filename);
    header("Content-Disposition:attachment;filename = ".$file);
    header("Accept-ranges:bytes");
    header("Accept-length:".filesize($file));
    readfile($filename);
} else {
    echo "<script>alert('文件不存在')</script>";
}

```
