# html2pdf 中文显示?或者乱码解决

html2pdf下载：[https://github.com/spipu/html2pdf](https://github.com/spipu/html2pdf)  
**一、**  
1、下载字体文件：simfang.ttf，地址：[https://pan.baidu.com/s/1JOH5AWD_0tWUU4nmLPe5FQ](https://pan.baidu.com/s/1JOH5AWD_0tWUU4nmLPe5FQ)  
2、添加字体   
```php
//TCPDF_FONTS类:/path/vendor/tecnickcom/tcpdf/include/tcpdf_fonts.php
require_once __DIR__.'/vendor/tecnickcom/tcpdf/include/tcpdf_fonts.php';
TCPDF_FONTS::addTTFfont('/path/simfang.ttf');
```
3、设置默认字体，例子  
```php
require __DIR__.'/vendor/autoload.php';
use Spipu\Html2Pdf\Html2Pdf;

$html2pdf = new Html2Pdf();
$html2pdf->addFont('simfang');
$html2pdf->setDefaultFont('simfang');
$html2pdf->pdf->SetFont('simfang', '', 20);
$html2pdf->writeHTML('这是中文哦'); 
$html2pdf->output('example.pdf', 'I');
```
**二、**  
1、字体路径（/path/vendor/tecnickcom/tcpdf/fonts）下添加javiergb.php,  javiergb.php内容：  
```php
<?php
/*
This font definition is basically stsongstdlight.php
The changes I made are commented in place.
Javier de Lorenzo-Cáceres 9/SEP/2009
info@civicom.eu
Tenerife - Canary Islands - Spain
*/

$type = 'cidfont0';
// $name = 'STSongStd-Light-Acro';    // TCPDF name doesn't show the apostrophe
$name = 'AdobeSongStd-Light';        // name as Reader 8 and 9.1

// $displayname = 'STSong Light (Simp. Chinese)';
$displayname = 'Adobe Song Std L';    // Reader 9.1

$desc = array(
    'Ascent' => 752,
    'Descent' => -271,
    'CapHeight' => 737,
    'Flags' => 6,
    'FontBBox' => '[-25 -254 1000 880]',
    'ItalicAngle' => 0,
    'StemV' => 58,
    'Style' => '<< /Panose <000000000400000000000000> >>',
);

// underline position, needs checking:
$up = -130;
$ut = 40;

$dw=1000;

$cw = array(
    32 => 207, 33 => 270, 34 => 342, 35 => 467, 36 => 462, 37 => 797, 38 => 710, 39 => 239, 40 => 374, 41 => 374,
    42 => 423, 43 => 605, 44 => 238, 45 => 375, 46 => 238, 47 => 334, 48 => 462, 49 => 462, 50 => 462, 51 => 462,
    52 => 462, 53 => 462, 54 => 462, 55 => 462, 56 => 462, 57 => 462, 58 => 238, 59 => 238, 60 => 605, 61 => 605,
    62 => 605, 63 => 344, 64 => 748, 65 => 684, 66 => 560, 67 => 695, 68 => 739, 69 => 563, 70 => 511, 71 => 729,
    72 => 793, 73 => 318, 74 => 312, 75 => 666, 76 => 526, 77 => 896, 78 => 758, 79 => 772, 80 => 544, 81 => 772,
    82 => 628, 83 => 465, 84 => 607, 85 => 753, 86 => 711, 87 => 972, 88 => 647, 89 => 620, 90 => 607, 91 => 374,
    92 => 333, 93 => 374, 94 => 606, 95 => 500, 96 => 239, 97 => 417, 98 => 503, 99 => 427, 100 => 529, 101 => 415,
    102 => 264, 103 => 444, 104 => 518, 105 => 241, 106 => 230, 107 => 495, 108 => 228, 109 => 793, 110 => 527, 111 => 524,
    112 => 524, 113 => 504, 114 => 338, 115 => 336, 116 => 277, 117 => 517, 118 => 450, 119 => 652, 120 => 466, 121 => 452,
    122 => 407, 123 => 370, 124 => 258, 125 => 370, 126 => 605,
);

// CID Information
$enc='UniGB-UTF16-H';
$cidinfo=array('Registry'=>'Adobe','Ordering'=>'GB1','Supplement'=> '5');
```
2、设置默认字体，例子  
```php
require __DIR__.'/vendor/autoload.php';
use Spipu\Html2Pdf\Html2Pdf;

$html2pdf = new Html2Pdf();
$html2pdf->addFont('javiergb');
$html2pdf->setDefaultFont('javiergb');
$html2pdf->pdf->SetFont('javiergb', '', 20);
$html2pdf->writeHTML('这是中文哦！'); 
$html2pdf->output('example.pdf', 'I');
```

