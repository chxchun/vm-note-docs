# 简单的xml 解析类

```php
<?php
/**
 * * xml解析器 基类
 * */
class Basexmlpaser
{
  /**
 *   * 解析获得数组数据的信息
 *   * @param string $xmlString 字符串格式xml
 *   * @return SimpleXMLElement
 *   */
  public function parser_string($xmlString)
  {
    return simplexml_load_string($xmlString);
  }

  /**
 *   * 解析获得数组数据的信息
 *   * @param string $filename xml文件名
 *   * @return SimpleXMLElement
 *   */
  public function parser_file($filename)
  {
        return simplexml_load_file($filename);
  }

  /**
 *   * 通过属性名获得SimpleXMLElement的属性值
 *   * @param SimpleXMLElement $simplexml
 *   * @param string $attributename  要获得的属性名
 *   * @return string
 *   */
  public function getAttribute($simplexml, $attributename)
  {
        if (get_class($simplexml) != "SimpleXMLElement")
            {
              return null;
    }
    $attri = $simplexml->attributes();
    if ($attri)
            {
              return (string)$attri[$attributename];
    }
    else
      return null;
  }

  /**
 *   * 通过属性名和属性值获得节点的text
 *   * @param SimpleXMLElement $simplexml
 *   * @param string $attributename
 *   * @param string $attributeval
 *   * @param number $index
 *   * @return NULL|SimpleXMLElement|string
 *   */
  public function getTextByAttribute($simplexml,  $attributename, $attributeval, $index = 0)
  {
        if (!$simplexml || get_class($simplexml) != "SimpleXMLElement")
            {
              return null;
    }
    $res = (array)$simplexml;
    $i = 0;
    foreach ($simplexml as $element => $tmp)
            {
              if ($this->getAttribute($tmp, $attributename) == $attributeval)
                  {
                    //php5.3版本
        if (stristr(PHP_VERSION, "5.3"))
                        {
                          $temarr = (array)$tmp;
          return (string)$temarr[0];
        }
        return (string)$res[$i];
      }
      $i++;
    }
    return null;
  }

  /**
 *   * 通过属性名和属性值获得节点
 *   * @param SimpleXMLElement $simplexml
 *   * @param string $attributename
 *   * @param string $attributeval
 *   * @param number $index
 *   * @return NULL|SimpleXMLElement
 *   */
  public function getSimpleXMLElementByAttribute($simplexml,  $attributename, $attributeval)
  {
        if (!$simplexml || get_class($simplexml) != "SimpleXMLElement")
            {
              return null;
    }
    foreach ($simplexml as $element => $tmp)
            {
              if ($this->getAttribute($tmp, $attributename) == $attributeval)
                  {
                    return $tmp;
      }
    }
    return null;
  }

  /**
 *   * 获得SimpleXMLElement某节点的文本
 *   * @param SimpleXMLElement $simplexml
 *   * @param number $index
 *   * @return NULL|string
 *   */
  public function getNodeText($simplexml, $index = 0)
  {
        if (!$simplexml || get_class($simplexml) != "SimpleXMLElement")
            {
              return null;
    }
    $res = (array)$simplexml;
    return isset($res[$index]) ? (string)$res[$index] : "";
  }
}

```
