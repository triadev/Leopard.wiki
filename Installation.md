# Installation

## Composer
> composer require triadev/laravel-elasticsearch-odm

## Application
The package is registered through the package discovery of laravel and Composer.
>https://laravel.com/docs/5.7/packages

Once installed you can now publish your config file and set your correct configuration for using the package.
```php
php artisan vendor:publish --provider="Triadev\Es\ODM\Provider\ServiceProvider" --tag="config"
```

This will create a file ```config/triadev-elasticsearch-odm.php```.

```php
php artisan vendor:publish --provider="Triadev\Es\ODM\Provider\ServiceProvider" --tag="database"
```

This will create a mapping directory at ```database/mappings```.