## Server Requirements
 * `PHP 5.3.2` or newer
 * `Composer` [Download](https://getcomposer.org)
 * `Node.JS` [Download](http://nodejs.org)
 * `MySQL`

## Installing
For the purposes of this tutorial, we're going to assume that you're installing the website to `/var/www/ftcscouting`

1. Clone the repository: `git clone https://github.com/MidKnightMadness/ftcscouting.git`
2. Navigate to the repository: `cd ftcscouting`
3. Install required composer dependencies: `composer install`
4. Install required Node.JS dependencies: `npm install`
5. Configure database credentials by editing `.env`. If that file does not exist, copy `.env.example` to `.env`
6. Migrate the database -- Create the database Schema `php artisan migrate`
7. Configure nginx/apache

## Sample Nginx Configuration
    server {
        listen 80;
        server_name ftcscouting;

        root /var/www/ftcscouting/public;
        index index.php index.html index.htm;

        location / {
             try_files $uri $uri/ /index.php$is_args$args;
        }

        location ~ \.php$ {
                try_files $uri /index.php =404;
                fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;
        }
    }

