# Multi-Vendor Marketplace — Backend (Laravel API)

REST API for the marketplace: authentication (Sanctum tokens), vendors, products, categories, cart, orders, commissions and reviews. It is consumed by the Nuxt frontend in `../frontend`.

- Laravel 12, PHP 8.2+
- Auth: Laravel Sanctum (Bearer tokens)
- All routes live in `routes/api.php` under the `/api` prefix

---

## Local development

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve --port=8000
```

API base URL: `http://localhost:8000/api`

Seeded demo accounts (password: `password`):

| Role     | Email                     |
|----------|---------------------------|
| Admin    | admin@marketplace.com     |
| Vendor   | vendor1@marketplace.com   |
| Vendor   | vendor2@marketplace.com   |
| Customer | customer@marketplace.com  |

---

## Deploying on Ubuntu (22.04 / 24.04)

This guide uses these example domains. Replace them with your own:

| Service  | Domain                              |
|----------|-------------------------------------|
| API      | `vendors-api.gurpreetsandhu.tech`   |
| Frontend | `vendors.gurpreetsandhu.tech`       |

Stack: **Nginx + PHP-FPM 8.3 + MySQL + Let's Encrypt SSL**.

### 1. Install system packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y software-properties-common curl git unzip

# PHP 8.3 (Ubuntu 22.04 needs the ondrej PPA; 24.04 ships 8.3 already)
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt install -y php8.3-fpm php8.3-cli php8.3-mysql php8.3-sqlite3 \
  php8.3-mbstring php8.3-xml php8.3-curl php8.3-zip php8.3-bcmath \
  php8.3-intl php8.3-gd

# Nginx and MySQL
sudo apt install -y nginx mysql-server

# Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

### 2. Create the database

```bash
sudo mysql
```

```sql
CREATE DATABASE marketplace CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'marketplace'@'localhost' IDENTIFIED BY 'CHANGE_ME_STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON marketplace.* TO 'marketplace'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> SQLite also works for small deployments. Set `DB_CONNECTION=sqlite`, create `database/database.sqlite`, and make sure the `database/` folder is writable by `www-data`.

### 3. Upload the code

```bash
sudo mkdir -p /var/www/multi-vendor
sudo chown $USER:$USER /var/www/multi-vendor
cd /var/www/multi-vendor
git clone <your-repo-url> .     # or upload with scp / rsync
cd backend
composer install --no-dev --optimize-autoloader
```

### 4. Configure `.env`

```bash
cp .env.example .env
php artisan key:generate
nano .env
```

Set at least these values:

```dotenv
APP_NAME=MarketHub
APP_ENV=production
APP_DEBUG=false
APP_URL=https://vendors-api.gurpreetsandhu.tech

# Allowed CORS origin(s). Exact scheme + host, no trailing slash.
# Separate multiple origins with commas.
FRONTEND_URL=https://vendors.gurpreetsandhu.tech

LOG_LEVEL=error

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=marketplace
DB_USERNAME=marketplace
DB_PASSWORD=CHANGE_ME_STRONG_PASSWORD

SESSION_DOMAIN=.gurpreetsandhu.tech
SANCTUM_STATEFUL_DOMAINS=vendors.gurpreetsandhu.tech
```

> **CORS:** `config/cors.php` reads its allowed origins from `FRONTEND_URL`. If the frontend gets *"No 'Access-Control-Allow-Origin' header"*, check that this value matches the browser's origin exactly. Then run `php artisan config:cache` again.

### 5. Migrate, link storage, cache

```bash
php artisan migrate --force
php artisan db:seed --force        # optional: demo data (first deploy only)
php artisan storage:link
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 6. File permissions

```bash
sudo chown -R www-data:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
# If using SQLite:
# sudo chown -R www-data:www-data database
```

### 7. Nginx site

Create `/etc/nginx/sites-available/vendors-api`:

```nginx
server {
    listen 80;
    server_name vendors-api.gurpreetsandhu.tech;
    root /var/www/multi-vendor/backend/public;
    index index.php;

    client_max_body_size 20M;   # product image uploads

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_hide_header X-Powered-By;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

> Do **not** add your own `Access-Control-*` headers or an `OPTIONS` block in Nginx. Laravel handles CORS, and duplicate headers make the browser reject the response.

Enable it:

```bash
sudo ln -s /etc/nginx/sites-available/vendors-api /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

### 8. SSL (Let's Encrypt)

Point the domain's DNS **A record** to the server IP first, then run:

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d vendors-api.gurpreetsandhu.tech
```

Certbot sets up automatic renewal.

### 9. Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
```

### 10. Scheduler and queue worker (optional)

Add the Laravel scheduler to cron (`sudo crontab -u www-data -e`):

```cron
* * * * * cd /var/www/multi-vendor/backend && php artisan schedule:run >> /dev/null 2>&1
```

If you start using queued jobs (`QUEUE_CONNECTION=database`), run a worker with systemd or Supervisor:

```bash
php artisan queue:work --sleep=3 --tries=3
```

### 11. Verify

```bash
# API responds
curl -i https://vendors-api.gurpreetsandhu.tech/api/categories

# CORS preflight returns Access-Control-Allow-Origin
curl -i -X OPTIONS https://vendors-api.gurpreetsandhu.tech/api/register \
  -H "Origin: https://vendors.gurpreetsandhu.tech" \
  -H "Access-Control-Request-Method: POST"
```

---

## Updating an existing deployment

```bash
cd /var/www/multi-vendor/backend
php artisan down
git pull
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache && php artisan route:cache && php artisan view:cache
sudo systemctl reload php8.3-fpm
php artisan up
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| CORS error in browser | `FRONTEND_URL` must exactly match the frontend origin. The frontend must call `/api/...` paths. Run `php artisan config:cache` after changing `.env`. |
| 500 error | Check `storage/logs/laravel.log` and `/var/log/nginx/error.log`. This is often a permissions problem on `storage/`. |
| `.env` changes ignored | Config is cached. Run `php artisan config:clear && php artisan config:cache`. |
| Uploaded images 404 | Run `php artisan storage:link`. |
| 413 Request Entity Too Large | Raise `client_max_body_size` in Nginx, and `upload_max_filesize` / `post_max_size` in `/etc/php/8.3/fpm/php.ini`. |
