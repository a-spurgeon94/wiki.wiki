## Installing Composer

Install composer by running
```
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```

## Installing Laravel

```
composer global require "laravel/installer"
```

Add the composer executable to the Path environment, so to that the Laravel executable can be found.
```
PATH=$PATH:~/.composer/vendor/bin
```

## Other
Set the application key
```
php artisan key:generate
```
_Note:  If the application key is not set, your user sessions and other encrypted data will not be secure!_

## Permissions
Directories within the storage and the bootstrap/cache directories should be writable.
```
chmod -R 777 storage
chmod -R 777 bootstrap/cache
```