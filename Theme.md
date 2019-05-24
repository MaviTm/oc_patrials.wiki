# Events for theme setting 
```php
Event::listen('eloquent.updating: Cms\Models\ThemeData', function($model){
            // data ex: {"id":6,"theme":"gokay","data":{"theme-color":"winatbet", ...},"created_at":"2019-05-24 08:41:42","updated_at":"2019-05-24 09:20:03"}
            \Log::debug("upadete before ".json_encode($model));
        });

        Event::listen('eloquent.updated: Cms\Models\ThemeData', function($model){
            // data ex: {"id":6,"theme":"gokay","data":{"theme-color":"#2222", ...},"created_at":"2019-05-24 08:41:42","updated_at":"2019-05-24 09:20:03"}
            \Log::debug("upadete after ".json_encode($model));
        });
```
## or 
```php
ThemeData::extend(function($model){
            $model->bindEvent('model.afterSave', function () use ($model) {
                \Log::info(" after".json_encode($model));
            });
            $model->bindEvent('model.beforeSave', function () use ($model) {
                \Log::info(" before ".json_encode($model));
            });
        });
```