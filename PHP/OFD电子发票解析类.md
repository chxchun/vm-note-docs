# OFD电子发票解析类

```php
<?php
/**
 * ofd电子发票解析
 */

class OfdParser
{
    protected $baseDir;
    protected $error;

    protected $invoiceType; // 发票类型
    protected $invoiceCode; // 发票代码
    protected $invoiceNum;  // 发票号
    protected $invoiceDate; // 开票日期
    protected $checkCode;   // 校验码
    protected $machineNo;   // 机器编码
    protected $password;    // 密码区

    // 购方信息
    protected $buyName;
    protected $buyNum;
    protected $buyAddress;
    protected $buyBank;
    // 销方信息
    protected $saleName;
    protected $saleNum;
    protected $saleAddress;
    protected $saleBank;

    // 开票人
    protected $payee; // 收款人
    protected $checker; // 复核
    protected $noteDrawer; // 开票人

    // 价税信息
    protected $totalAmount; // 合计金额
    protected $totalTax; // 合计税额
    protected $invoiceAmount; // 价税合计
    protected $invoiceRemark; // 备注
    // 商品详情
    protected $goodsList = [];

    public function __construct($ofdFile, $outputDir)
    {
        if (!file_exists($ofdFile)) {
            $this->error[] = 'ofd文件不存在！';
            return;
        }
        if (!file_exists($outputDir)) {
            mkdir($outputDir);
        }
        $outputDir .= basename($ofdFile);
        if (!file_exists($outputDir)) {
            mkdir($outputDir);
        }
        $zip     = new ZipArchive();
        $openRes = $zip->open($ofdFile);
        if ($openRes === true) {
            $zip->extractTo($outputDir);
            $zip->close();
        } else {
            $this->error[] = '解压文件失败！';
            return;
        }
        $this->baseDir = $outputDir;
    }

    public function parser()
    {
        if (!empty($this->error)) {
            return;
        }
        $originalInvoiceFile = $this->getOriginalInvoiceXml();
        if (!empty($this->error)) {
            return;
        }
        if (empty($originalInvoiceFile) || !file_exists($originalInvoiceFile)) {
            $this->error[] = 'original_invoice.xml不存在！ ' . __FUNCTION__ . ' line = ' . __LINE__;
        }
        try {
            $dom = new DOMDocument();
            $dom->load($originalInvoiceFile);
            $result = $this->getArray($dom->documentElement);
            $this->parserInvoice($result);
            $this->parserGoods($result);
        } catch (Exception $exception) {
            $this->error[] = $exception->getMessage();
            return;
        }
    }

    public function toArray()
    {
        if (!empty($this->error)) {
            return [];
        }
        $this->clearBaseDir();

        return [
            'invoice_type'    => $this->invoiceType,
            'invoice_code'    => $this->invoiceCode,
            'invoice_num'     => $this->invoiceNum,
            'invoice_date'    => $this->invoiceDate,
            'check_code'      => $this->checkCode,
            'buy_name'        => $this->buyName,
            'buy_num'         => $this->buyNum,
            'buy_address'     => $this->buyAddress,
            'buy_bank'        => $this->buyBank,
            'password'        => $this->password,
            'sale_name'       => $this->saleName,
            'sale_num'        => $this->saleNum,
            'sale_address'    => $this->saleAddress,
            'sale_bank'       => $this->saleBank,
            'payee'           => $this->payee,
            'checker'         => $this->checker,
            'note_drawer'     => $this->noteDrawer,
            'total_amount'    => $this->totalAmount,
            'total_tax'       => $this->totalTax,
            'invoice_amount'  => $this->invoiceAmount,
            'invoice_remark'  => $this->invoiceRemark,
            'invoice_content' => json_encode(['goodsList' => $this->goodsList]),
        ];
    }

    public function getError()
    {
        return $this->error;
    }

    public function clearBaseDir()
    {
        $this->deleteDir($this->baseDir);
    }

    protected function deleteDir($path)
    {
        if (is_dir($path)) {
            $dirs = scandir($path);
            foreach ($dirs as $dir) {
                if ($dir != '.' && $dir != '..') {
                    $sonDir = $path . DIRECTORY_SEPARATOR . $dir;
                    if (is_dir($sonDir)) {
                        $this->deleteDir($sonDir);
                        @rmdir($sonDir);
                    } else {
                        @unlink($sonDir);
                    }
                }
            }
            @rmdir($path);
        }
    }

    protected function parserInvoice($result)
    {
        if (!isset($result['fp:InvoiceCode']) || empty($this->invoiceCode = $this->getNodesText($result['fp:InvoiceCode']))) {
            $this->error[] = '未获取到发票代码！';
            return;
        }
        if (!isset($result['fp:InvoiceNo']) || empty($this->invoiceNum = $this->getNodesText($result['fp:InvoiceNo']))) {
            $this->error[] = '未获取到发票号码！';
            return;
        }
        $this->invoiceType = $this->getNodesText(isset($result['fp:TypeCode']) ? $result['fp:TypeCode'] : []);
        if (!isset($result['fp:IssueDate']) || empty($this->invoiceDate = $this->getNodesText($result['fp:IssueDate']))) {
            $this->error[] = '未获取到开票日期！';
            return;
        }
        if (!isset($result['fp:InvoiceCheckCode']) || empty($this->checkCode = $this->getNodesText($result['fp:InvoiceCheckCode']))) {
            $this->error[] = '未获取到校验码！';
            return;
        }
        $this->machineNo = $this->getNodesText(isset($result['fp:MachineNo']) ? $result['fp:MachineNo'] : []);
        if (!isset($result['fp:TaxControlCode']) || empty($this->password = $this->getNodesText($result['fp:TaxControlCode']))) {
            $this->error[] = '未获取到密码区信息！';
            return;
        }

        $buyer = isset($result['fp:Buyer'][0]) ? $result['fp:Buyer'][0] : [];
        if (empty($buyer)) {
            $this->error[] = '未获取到购方信息！';
            return;
        }
        if (!isset($buyer['fp:BuyerName']) || empty($this->buyName = $this->getNodesText($buyer['fp:BuyerName']))) {
            $this->error[] = '未获取到购方名称！';
            return;
        }
        if (!isset($buyer['fp:BuyerTaxID']) || empty($this->buyNum = $this->getNodesText($buyer['fp:BuyerTaxID']))) {
            $this->error[] = '未获取到购方税号！';
            return;
        }
        $this->buyAddress = $this->getNodesText(isset($buyer['fp:BuyerAddrTel']) ? $buyer['fp:BuyerAddrTel'] : []);
        $this->buyBank    = $this->getNodesText(isset($buyer['fp:BuyerFinancialAccount']) ? $buyer['fp:BuyerFinancialAccount'] : []);

        $saller = isset($result['fp:Seller'][0]) ? $result['fp:Seller'][0] : [];
        if (!isset($saller['fp:SellerName']) || empty($this->saleName = $this->getNodesText($saller['fp:SellerName']))) {
            $this->error[] = '未获取到销方名称！';
            return;
        }
        if (!isset($saller['fp:SellerTaxID']) || empty($this->saleNum = $this->getNodesText($saller['fp:SellerTaxID']))) {
            $this->error[] = '未获取到销方税号！';
            return;
        }
        $this->saleAddress = $this->getNodesText(isset($saller['fp:SellerAddrTel']) ? $saller['fp:SellerAddrTel'] : []);
        $this->saleBank    = $this->getNodesText(isset($saller['fp:SellerFinancialAccount']) ? $saller['fp:SellerFinancialAccount'] : []);

        if (!isset($result['fp:TaxInclusiveTotalAmount']) || empty($this->invoiceAmount = $this->getNodesText($result['fp:TaxInclusiveTotalAmount']))) {
            $this->error[] = '未获取到价税合计金额！';
            return;
        }
        if (!isset($result['fp:TaxExclusiveTotalAmount']) || empty($this->totalAmount = $this->getNodesText($result['fp:TaxExclusiveTotalAmount']))) {
            $this->error[] = '未获取到金额！';
            return;
        }
        if (!isset($result['fp:TaxTotalAmount'])) {
            $this->error[] = '未获取到税额！';
            return;
        }
        $this->totalTax = $this->getNodesText($result['fp:TaxTotalAmount']);

        $this->payee         = $this->getNodesText(isset($result['fp:Payee']) ? $result['fp:Payee'] : []);
        $this->checker       = $this->getNodesText(isset($result['fp:Checker']) ? $result['fp:Checker'] : []);
        $this->noteDrawer    = $this->getNodesText(isset($result['fp:InvoiceClerk']) ? $result['fp:InvoiceClerk'] : []);
        $this->invoiceRemark = $this->getNodesText(isset($result['fp:Note']) ? $result['fp:Note'] : []);
    }

    protected function parserGoods($result)
    {
        if (!isset($result['fp:GoodsInfos'][0]) || !isset($result['fp:GoodsInfos'][0]['fp:GoodsInfo'])) {
            $this->error[] = '为获取到开票商品信息！';
            return;
        }
        $goodsInfo = $result['fp:GoodsInfos'][0]['fp:GoodsInfo'];
        $arr       = isset($goodsInfo[0]) ? $goodsInfo : [$goodsInfo];
        foreach ($arr as $index => $row) {
            // 项目名称
            $item = isset($row['fp:Item']) ? $this->getNodesText($row['fp:Item']) : '';
            if (empty($item)) {
                $this->error[] = ($index + 1) . '行未获取到开票项目名称！';
                return;
            }
            // 规格型号
            $specification = isset($row['fp:Specification']) ? $this->getNodesText($row['fp:Specification']) : '';
            // 单位
            $unit = isset($row['fp:MeasurementDimension']) ? $this->getNodesText($row['fp:MeasurementDimension']) : '';
            // 数量
            $quantity = isset($row['fp:Quantity']) ? $this->getNodesText($row['fp:Quantity']) : '1';
            // 单价
            $price = isset($row['fp:Price']) ? $this->getNodesText($row['fp:Price']) : '';
            // 金额
            $amount = isset($row['fp:Amount']) ? $this->getNodesText($row['fp:Amount']) : '';
            // 税率
            $taxRate = isset($row['fp:TaxScheme']) ? $this->getNodesText($row['fp:TaxScheme']) : '';
            // 税额
            $taxAmount = isset($row['fp:TaxAmount']) ? $this->getNodesText($row['fp:TaxAmount']) : '';
            if ($amount == '') {
                $this->error[] = ($index + 1) . '行未获取到金额！';
                return;
            }
            if ($taxAmount == '') {
                $this->error[] = ($index + 1) . '行未获取到税额！';
                return;
            }

            $this->goodsList[] = compact('item', 'specification', 'unit', 'quantity', 'amount', 'price', 'taxRate', 'taxAmount');
        }
    }

    protected function getOriginalInvoiceXml()
    {
        if (!file_exists($this->baseDir . DIRECTORY_SEPARATOR . 'OFD.xml')) {
            $this->error[] = 'OFD.xml文件不存在！';
            return '';
        }
        $this->baseDir = dirname($this->baseDir . DIRECTORY_SEPARATOR . 'OFD.xml');
        try {
            $dom = new DOMDocument();
            $dom->load($this->baseDir . DIRECTORY_SEPARATOR . 'OFD.xml');
            $result = $this->getArray($dom->documentElement);
            if (!isset($result['ofd:DocBody']['ofd:DocRoot'])) {
                $this->error[] = '文档解析错误！ ' . __FUNCTION__ . ' line = ' . __LINE__;
                return '';
            }
            $document = $this->getNodesText($result['ofd:DocBody']['ofd:DocRoot']);
            if (!file_exists($this->baseDir . DIRECTORY_SEPARATOR . $document)) {
                $this->error[] = 'Document.xml不存在！ ' . __FUNCTION__ . ' line = ' . __LINE__;
                return '';
            }
            $dom->load($this->baseDir . DIRECTORY_SEPARATOR . $document);
            $result = $this->getArray($dom->documentElement);
            if (!isset($result['ofd:Attachments'])) {
                $this->error[] = '文档解析错误！ ' . __FUNCTION__ . ' line = ' . __LINE__;
                return '';
            }
            $docDir      = dirname($this->baseDir . DIRECTORY_SEPARATOR . $document);
            $attachments = $this->getNodesText($result['ofd:Attachments']);
            if (!file_exists($docDir . DIRECTORY_SEPARATOR . $attachments)) {
                $this->error[] = 'Attachments.xml不存在！ ' . __FUNCTION__ . ' line = ' . __LINE__;
                return '';
            }
            $dom->load($docDir . DIRECTORY_SEPARATOR . $attachments);
            $result = $this->getArray($dom->documentElement);
            if (isset($result['ofd:Attachment']['ofd:FileLoc']) && !empty($originalInvoiceFile = $this->getNodesText($result['ofd:Attachment']['ofd:FileLoc']))) {
                return dirname($docDir . DIRECTORY_SEPARATOR . $attachments) . DIRECTORY_SEPARATOR . $originalInvoiceFile;
            }
        } catch (Exception $exception) {
            $this->error[] = $exception->getMessage();
            return '';
        }

        return '';
    }

    private function getNodesText($node)
    {
        if (isset($node['#text'])) {
            return $node['#text'];
        }

        return isset($node[0]['#text']) ? $node[0]['#text'] : '';
    }

    private function getArray($node)
    {
        $array = [];
        if ($node->hasAttributes()) {
            foreach ($node->attributes as $attr) {
                $array[$attr->nodeName] = $attr->nodeValue;
            }
        }

        if ($node->hasChildNodes()) {
            if ($node->childNodes->length == 1) {
                $array[$node->firstChild->nodeName] = $this->getArray($node->firstChild);
            } else {
                foreach ($node->childNodes as $childNode) {
                    if ($childNode->nodeType != XML_TEXT_NODE) {
                        $array[$childNode->nodeName][] = $this->getArray($childNode);
                    }
                }
            }
        } else {
            return $node->nodeValue;
        }

        return $array;
    }
}

```
