# Eloquent 一对一、一对多多态

***本文档基于laravel6.0***  
参考文档：[https://laravelacademy.org/post/19975#toc-10](https://laravelacademy.org/post/19975#toc-10)  
现有情况：  
购物车表：cart_info(id, product_id, is_package, ...)  
商品表：product_info(id, ....)  
组合商品(多个商品组合成一个商品)表：package_info(id, ...)  
购物车表通过is_package区分商品是否为组合，n：普通商品，y：组合商品；  
根据当前情况需建立一对多(一对多类似)多态关联关系，但laravel默认情况是按类型区分字段是类名，情况如下：  
App\Models\CartInfo  
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class CartInfo extends Model {
    protected $table = 'cart_info';

    public function product()
    {
        return $this->morphTo('product', 'is_package');
    }
}

```

App\Models\ProductInfo   
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class ProductInfo extends Model {
    protected $table = 'product_info';
    
    public function carts()
    {
        return $this->morphMany(CartInfo::class, 'product', 'is_package');
    }
}

```

App\Models\PackageInfo   
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class PackageInfo extends Model {
    protected $table = 'package_info';
    
    public function carts()
    {
        return $this->morphMany(CartInfo::class, 'product', 'is_package');
    }
}

```

**1、购物车查询如下**  
```php
$carts = CartInfo::with(['product'])->selectRaw('id, product_id, is_package')->limit(2)->get();
print_r($carts->toArray());
```
报错：  
![image.png](../static/uploads/2022-11-09-cdlk1stql1nuk5jq89d0.png)  
这是因为数据库存的is_package为n，默认关联查询将n当作关联Model类名导致报错！  
查看morphTo源码，236行发现class是通过$this->{\$type}获取，对应上CartInfo::cart方法代码即为$this->is_package等于n，所以直接将n作为class创建关联模型：  
![image.png](../static/uploads/2022-11-09-cdlk3m5ql1nuk5jq89dg.png)  
解决方法：  
通过源码分析，其实很快明白如果$this->{\$type}获取到的是关联模型Class不就完美解决了么，于是修改CartInfo如下：  
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class CartInfo extends Model {
    protected $table = 'cart_info';
    // 为了toArray查看实际值，添加append属性morph_type
    public $appends = [
        'morph_type'
    ];

    public function product()
    {
        //开始用了type=is_package,但若用修改器修改is_package属性，则原有值会被修改，期望保留原有n/y值
        //故添加访问器getMorphTypeAttribute，然后type参数传morph_type
        return $this->morphTo('product', 'morph_type');
    }
    
    // 添加访问器获取morph_type属性
    public function getMorphTypeAttribute()
    {
        if ($this->is_package == 'n') {
            return ProductInfo::class;
        } elseif ($this->is_package == 'y') {
            return PackageInfo::class;
        } else {
            return null;
        }
    }
}

```
与上文相同的购物车查询输出：  
![image.png](../static/uploads/2022-11-09-cdll7ctql1nuk5jq89e0.png)  

**2、ProductInfo获取PackageInfo关联查询**  
比如查询某商品被多少人收藏购物车中：  
```php
$product = ProductInfo::find(46496);
print_r($product->carts()->count());
// 输出：carts num = 0
```
查看执行的sql，发现与期望不符，实际执行的sql:  
```sql
select count(*) as aggregate from `cart_info` where `cart_info`.`product_id` = 46496 and `cart_info`.`product_id` is not null and `cart_info`.`is_package` = 'App\Models\ProductInfo'
```

数据库存的is_package为n/y，查询使用了is_package=类名App\Models\ProductInfo  
所以需将查询条件更改，源码Illuminate\Database\Eloquent\Relations\MorphOneOrMany  
![image.png](../static/uploads/2022-11-09-cdllsjtql1nuk5jq89eg.png)  
38行获取$parent->getMorphClass()赋值给$this->morphClass，然后53行中使用$this->morphClass作为where的条件值，这里$parent为App\Models\ProductInfo，$this->morphType=is_package，所以53行添加条件为`cart_info`.`is_package` = 'App\Models\ProductInfo'；  
综上，重写parent的getMorphClass方法，返回n即可，App\Models\ProductInfo修改如下：  
```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class ProductInfo extends Model {
    protected $table = 'product_info';
    
    public function carts()
    {
        return $this->morphMany(CartInfo::class, 'product', 'is_package');
    }

    public function getMorphClass()
    {    
        // App\models\PacakageInfo 的这里则返回y
        return 'n';
    }
}

```
重写执行查询输出carts num = 1  
执行sql:  
```sql
select count(*) as aggregate from `cart_info` where `cart_info`.`product_id` = 46496 and `cart_info`.`product_id` is not null and `cart_info`.`is_package` = 'n'
```
