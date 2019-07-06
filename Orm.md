# SQL string
```php
<?php
$sql = $query->toSql();
foreach($query->getBindings() as $binding)
{
    $value = is_numeric($binding) ? $binding : "'".$binding."'";
    $sql = preg_replace('/\?/', $value, $sql, 1);
}
throw new \October\Rain\Exception\ApplicationException($sql);
```