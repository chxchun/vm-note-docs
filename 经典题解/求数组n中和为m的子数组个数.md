# 求数组n中和为m的子数组个数

#### 描述  
1、数组n元素都为正整数，不重复，由小到大排序；  
2、可以从n中重复拿取元素；  
3、子数组中可以存在一个不属于n的元素，且该元素(正整数)小于n中的最小值；  

#### 例子1  
n = [2]  
m = 5  
满足的子数组：[1,2,2]  

#### 例子2  
n = [2,3]  
m = 5  
满足的子数组：[1,2,2]、[2,3]  

#### 例子3  
n = [3,4,5]  
m = 9  
满足的子数组：[3,3,3]、[4,5]、[1,3,5]、[1,4,4]、[2,3,4]  

#### 题解  
```php
<?php
$candidates = [3,4,5];
$target     = 9;
$x          = $candidates[0] > 1 ? range(1, $candidates[0] - 1) : []; // 外部元素
backtrack($candidates, $target, 0, 0, [], $res);
// 加入外部元素
foreach ($x as $v) {
    backtrack($candidates, $target, $v, 0, [$v], $res);
}

print_r($res);

function backtrack($candidates, $target, $sum, $begin, $path = [], &$res = [])
{
    if ($sum == $target) {
        $res[] = $path;
        return;
    }
    for ($i = $begin; $i < count($candidates); $i++) {
        $count = $candidates[$i] + $sum;
        if ($count <= $target) {
            $path[] = $candidates[$i];
            backtrack($candidates, $target, $count, $i, $path, $res);//如果每个数不可以重复拿，改为i+1
            array_pop($path);
        } else {
            break;
        }
    }
}


```
