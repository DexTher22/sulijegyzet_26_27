# Laravel

végpont - middleware - controller - policy - service - model 

### Projekt létrehozása

 composer create-project laravel/laravel Bemutato


### Szerver indítás

    php artisan serve

### postman, insomnia, insomnium - adat megjelenítése   

### Új .env appkey generálás

    php artisan key:generate

### php artisan parancsok

    php artisan list

https://github.com/backend2026N

### composer ne vegye figyelembe a php verziót:

	composer install --ignore-platform-req=php

### stubok láthatósága

	php artisan stub:publish
	
## PHP 8.4 beállítása

php_save mappa -> régi php
php84 -> php 8.4

php84 php.ini.development -> php.ini

extensions = openssl  
extensions = fileinfo   
extensions = mbstring  
extensions = zip  
extension_dir = "ext"  
extensions = pdo_mysql  

path változtatás a környezeti változókban, vagy másolás -> php


## 2026-11-10

### Timestamp ignorálása modellben

    public $timestamps = false; 


### parancsok

fresh migrate seed-del

    php artisan migrate:fresh --seed

parancs létrehozása

    php artisan make:command CreateServiceCommand


# Test

## 2026-12-01

	php artisan make:test DiscountTest --unit 

	php artisan test

	php artisan test --filter=test_neve
