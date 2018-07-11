## Development Notes in preparation for full documentation

```sh
laravel new hello-cms
cd hello-cms
composer require maxfactor\cms
npm install maxfactor-cms --dev
composer install
php artisan preset maxfactor
npm install
```

```
# .env

SESSION_DOMAIN=.hello-cms.test
```

```sh
npm run hot
```