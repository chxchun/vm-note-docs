# PHP对象传参

1、PHP普通数据类型传参是通过copy赋值，但是对象object的传参为传引用，在方法内对对象进行修改，对象会受到影响；  
2、特别的，数组要根据其值类型判断为copy赋值还是传引用，但是若数值里的值为objec，传入为引用，数组中的objec修改时，原数组对应object也会改变；  
3、想要对象原值不受影响，可以使用 clone object获取新对象传参。  
```php
test();
function test()
{
    //(1) 方法内改变了对象中的值
    $n1 = new N(10);
    var_dump($n1);
    C::testObject($n1);
    var_dump($n1);

    //(2) 数组的值为普通数据类型
    $array1 = [0];
    var_dump($array1);
    $obj1 = new C($array1);
    $obj1->change(2);
    var_dump($array1);

    //(3) 数组的值为object，因此传递的相当于一个引用数组，因此对数组内容修改，会导致$array2的内容改变
    $array2 = [new N(0)];
    var_dump($array2);
    $obj2 = new C($array2);
    $obj2->changeObject(2);
    var_dump($array2);

    //(4) clone object，$array3被改变，但是$array2保持不变
    $array3 = [clone $array2[0]];
    var_dump($array3);
    $obj3 = new C($array3);
    $obj3->changeObject(10);
    var_dump($array2);
    var_dump($array3);
}

class C {
    public $array;

    public function __construct($value) {
        $this->array = $value;
    }

    public function change($val)
    {
        foreach ($this->array as $k => $item) {
            $this->array[$k] = $val;
        }
    }

    public function changeObject($val)
    {
        foreach ($this->array as $k => $item) {
            $this->array[$k]->val = $val;
        }
    }

    public static function testObject(N $n)
    {
        $n->val = 100;
    }
}

class N {
    public $val;

    public function __construct($v) {
        $this->val = $v;
    }
}

/**
输出：
(1)
object(N)#1 (1) {
  ["val"]=>
  int(10)
}
object(N)#1 (1) {
  ["val"]=>
  int(100)
}

(2)
array(1) {
  [0]=>
  int(0)
}
array(1) {
  [0]=>
  int(0)
}

(3)
array(1) {
  [0]=>
  object(N)#3 (1) {
    ["val"]=>
    int(0)
  }
}
array(1) {
  [0]=>
  object(N)#3 (1) {
    ["val"]=>
    int(2)
  }
}

(4)
array(1) {
  [0]=>
  object(N)#5 (1) {
    ["val"]=>
    int(2)
  }
}
array(1) {
  [0]=>
  object(N)#3 (1) {
    ["val"]=>
    int(2)
  }
}
array(1) {
  [0]=>
  object(N)#5 (1) {
    ["val"]=>
    int(10)
  }
}
**/

```
