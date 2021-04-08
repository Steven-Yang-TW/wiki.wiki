# [Problem]composer create-project laravel/laravel --prefer-dist

> laravel/framework[v8.12.0, ..., 8.x-dev] require league/flysystem ^1.1 -> satisfiable by league/flysystem[1.1.0, ..., 1.x-dev].
>  
> league/flysystem[1.1.0, ..., 1.x-dev] require ext-fileinfo * -> it is missing from your system. Install or enable PHP's fileinfo extension.
>  
> Root composer.json requires laravel/framework ^8.12 -> satisfiable by laravel/framework[v8.12.0, ..., 8.x-dev].

### solution:

You should uncomment in your php.ini this line:

`extension=php_fileinfo.dll`

# [Problem] PDO連線失敗could not find driver

> 在PHP使用PDO連線時，若出現下列失敗訊息，代表在php.ini中未開啟PDO相關extension.
> 
> `PDOException: could not find driver in...`

### solution:

1. 開啟php.ini
2. 搜尋pdo
3. 將pdo相關的extension開啟

[[PHP] PDO連線失敗could not find driver](https://blog.cirich.com/2019/08/php-pdocould-not-find-driver.html)
