# Download Macro

To use:

```php
Route::download('/download', $filePath, $name, $headers);
```

Using Callback

```php
Route::download('/download', function () {
	return $filePath;
}), $name, $headers);
```
