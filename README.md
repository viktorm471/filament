## FILAMENT ADMIN PANEL LIVEWIRE

### FILAMENT INSTALLATION 

composer require filament/filament:"~4.0"

php artisan filament:install --panels

+ create user
php artisan make:filament-user

+ publish config
php artisan vendor:publish --tag=filament-config


### COMMENTS
if you need to run queue and logs
"npx concurrently -c \"#93c5fd,#c4b5fd,#fb7185,#fdba74\" \"php artisan serve\" \"php artisan queue:listen --tries=1\" \"php artisan pail --timeout=0\" \"npm run dev\" --names=server,queue,logs,vite --kill-others"


Mental model (remember this)
Laravel	            Filament

web.php routes	    Panel Providers
Controllers	        Livewire components
Blade views	        Filament layouts
Middleware in route Panel config


### COMMANDS
+ see routes --name=filament
php artisan route:list

### QUESTIONS