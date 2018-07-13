## Development Notes in preparation for full documentation

```sh
laravel new hello-cms
cd hello-cms
composer require maxfactor/cms
npm install maxfactor-cms --dev
composer install
php artisan preset maxfactor
npm install
```

```
# .env

SESSION_DOMAIN=.hello-cms.test
BROADCAST_DRIVER=pusher

# SET PUSHER API DETAILS
```

```php
// config/app.php

...
App\Providers\BroadcastServiceProvider::class, // Uncomment this line
...
```

```sh
php artisan migrate --seed
php artisan maxfactor:make:admin
npm run hot
```

Visit `admin.hello-cms.test` and enjoy ...