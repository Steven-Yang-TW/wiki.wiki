Laravel 與 JWT 搭配運用

1.利用composer引入jwt-auth：
> composer require tymon/jwt-auth

2.設定 config/jwt.php
> php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider"