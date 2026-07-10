# 回溯法算 c(m,r) 包含的组合

```php
/**
 * 回溯法算 c(m,r) 包含的组合
 * @param type $m
 * @param type $r
 */
function comb_recall($m, $r)
{
    if ($m < $r) {
        return array();
    }
    if ($m == $r) {
        return array(range(0, $r - 1));
    }
//  $count=0;
//  $total = 0;
    $result = array();

    //初始化定位数组，0 起始的位置 ，开始的选择必是位置 0，1，2
    $a = range(0, $r - 1);

    $cur = $r - 1;//当前是最后一个成员要移进
    do {
        //$total++;
        if ($a[$cur] - $cur <= $m - $r) {
            $tmp = array();
            //$count++;
            for ($j = 0; $j < $r; $j++) {
                $tmp[] = $a[$j];
                //echo $a[$j]." ";
            }
            $result[] = $tmp;
            //echo "<br>";
            $a[$cur]++;
            continue;
        } else {
            if ($cur == 0) {
//        echo $count."<br>"; //输出总数
//        echo "循环次数：$total";
                break;
            }

            $a[--$cur]++;
            for ($i = 1; $i < $r - $cur; $i++) {
                $a[$cur + $i] = $a[$cur] + $i;
            }
            if ($a[$cur] - $cur < $m - $r)
                $cur = $r - 1;
        }
    } while (1);
    return $result;
}

```
