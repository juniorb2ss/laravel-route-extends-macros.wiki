# Route With Middleware

To use:

```php
Route::redirect('/contact_us', 'anotherRoute')->middleware('middlewareGroupName');
```

Same to route name

```php
Route::redirect('/contact_us', 'anotherRoute')->name('contact');
```
