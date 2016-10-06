# View Macro

To use:

```php
Route::view('/contact', 'contact');
```

Return view `contact.*`

# View with data

```php
Route::view('/user', 'user', [
   'name' => 'Test',
]);
```
