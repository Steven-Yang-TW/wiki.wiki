Laravel 與 JWT 搭配運用

1.利用composer引入jwt-auth：
> composer require tymon/jwt-auth

2.設定 config/jwt.php
> php artisan vendor:publish --provider="Tymon\JWTAuth\Providers\LaravelServiceProvider"

3.產生 secret key
> php artisan jwt:secret

4.修改 app/Models/User.php，加入兩個function：getJWTIdentifier() 和 getJWTCustomClaims()

5.修改 config/auth.php