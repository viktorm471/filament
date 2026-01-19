## FILAMENT ADMIN PANEL LIVEWIRE
https://filamentphp.com/doc

### FILAMENT INSTALLATION

composer require filament/filament:"~4.0"

php artisan filament:install --panels

- do the migrations
  php artisan migrate

- create user
  php artisan make:filament-user

- publish config
  php artisan vendor:publish --tag=filament-config

- install vite
    npm install 

- change the composer json to run only vite and php
npm install concurrently --save-dev
"dev": "concurrently \"php artisan serve\" \"vite\""

- generate the key in .env
php artisan key:generate


### DEVELOPMENT

+ make a filament resource 
php artisan make:filament-resource UserResource

+ increase filament speed in php.ini

zend_extension=opcache
opcache.enable=1
opcache.memory_consumption=128
opcache.max_accelerated_files=10000

### COMMENTS


Mental model (remember this)
| Laravel                     | Filament                          |
|----------------------------|-----------------------------------|
| web.php routes             | Panel Providers                   |
| Controllers                | Livewire Page / Resource classes  |
| Blade views                | Filament layouts & components     |
| Route middleware           | Panel configuration & auth rules  |

### COMMANDS

- see routes --name=filament
  php artisan route:list

### QUESTIONS
