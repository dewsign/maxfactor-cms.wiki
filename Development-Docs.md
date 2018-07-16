## Development Notes in preparation for full documentation

```sh
laravel new hello-cms
cd hello-cms
composer require maxfactor/cms
php artisan preset maxfactor
npm install
```

```
# .env

SESSION_DOMAIN=.hello-cms.test
BROADCAST_DRIVER=pusher

# SET PUSHER API DETAILS
```

```sh
php artisan migrate --seed
php artisan maxfactor:make:admin
npm run hot
```

Visit `admin.hello-cms.test` and enjoy ...