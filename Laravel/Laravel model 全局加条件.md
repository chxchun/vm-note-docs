# Laravel model 全局加条件

在model中重写方法 registerGlobalScopes：  
```php
/**
 * @param \Illuminate\Database\Eloquent\Builder $builder
 * @return \Illuminate\Database\Eloquent\Builder
 */
public function registerGlobalScopes($builder)
{
    $builder = parent::registerGlobalScopes($builder);
    $builder->where('is_delete', 0);
    return $builder;
}
```
