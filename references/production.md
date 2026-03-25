# Production Deployment

## Supervisor Configuration

```ini
[program:octane]
command=php /var/www/html/artisan octane:start --host=0.0.0.0 --port=8000 --workers=auto --task-workers=auto --max-requests=500
directory=/var/www/html
user=www-data
autostart=true
autorestart=true
stopwaitsecs=10
stopsignal=QUIT
redirect_stderr=true
stdout_logfile=/var/log/supervisor/octane.log
stdout_logfile_maxbytes=10MB
stdout_logfile_backups=5
environment=HOME="/var/www/html",USER="www-data"
```

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start octane
```

## Nginx Reverse Proxy

```nginx
upstream octane {
    server 127.0.0.1:8000;
    keepalive 32;
}

server {
    listen 80;
    listen 443 ssl http2;
    server_name example.com;

    ssl_certificate /etc/ssl/certs/example.com.pem;
    ssl_certificate_key /etc/ssl/private/example.com.key;

    root /var/www/html/public;
    index index.php;
    charset utf-8;

    # Static files served by nginx directly
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # Everything else proxied to Octane
    location / {
        proxy_pass http://octane;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
        proxy_redirect off;
        proxy_buffering off;

        # WebSocket support (if needed)
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }

    # Deny hidden files
    location ~ /\.(?!well-known) {
        deny all;
    }
}
```

## Zero-Downtime Deployment Script

```bash
#!/bin/bash
set -e

APP_DIR="/var/www/html"
cd "$APP_DIR"

echo "==> Pulling latest code..."
git pull origin main

echo "==> Installing PHP dependencies..."
composer install --no-dev --optimize-autoloader --no-interaction

echo "==> Installing Node dependencies..."
npm ci

echo "==> Building frontend assets..."
npm run build

echo "==> Running migrations..."
php artisan migrate --force

echo "==> Clearing caches..."
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan event:cache

echo "==> Reloading Octane workers (zero-downtime)..."
php artisan octane:reload

echo "==> Restarting queue workers..."
php artisan queue:restart

echo "==> Done!"
```

**Why `octane:reload` instead of `octane:restart`:**
- `reload` gracefully finishes in-progress requests then boots new workers
- `restart` kills all workers immediately, dropping active connections
- Always use `reload` in production

## Health Check Endpoint

```php
// routes/web.php
Route::get('/health', function () {
    return response()->json([
        'status' => 'ok',
        'server' => 'swoole',
        'php' => PHP_VERSION,
        'memory' => round(memory_get_usage(true) / 1024 / 1024, 2) . 'MB',
        'peak_memory' => round(memory_get_peak_usage(true) / 1024 / 1024, 2) . 'MB',
    ]);
});
```

## Environment Variables

```env
OCTANE_SERVER=swoole
OCTANE_WORKERS=auto
OCTANE_TASK_WORKERS=auto
OCTANE_MAX_REQUESTS=500
OCTANE_HTTPS=false

# Swoole-specific
SWOOLE_LOG_LEVEL=2
SWOOLE_PACKAGE_MAX_LENGTH=10485760
```
