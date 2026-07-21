# Dockerized Laravel Project With CI/CD (github action)

## Project structure

```text
laravel-project/
│
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
├── resources/
├── routes/
├── storage/
├── .env
├── artisan
├── composer.json
├── Dockerfile
├── docker-compose.yml
│
└── docker/
    ├── nginx/
    ├── php/
    ├── supervisor/
    └── mysql/
```

## I have used this container
- PHP 8.2 FPM
- Nginx
- MySQL 8
- Redis
- Supervisor
- Scheduler
- Queue Worker
- Composer
- Node
- Mailpit
- phpMyAdmin

## Dockerfile
```bash
FROM php:8.2-fpm

# Install System Packages
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    curl \
    zip \
    libzip-dev \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    libonig-dev \
    libxml2-dev \
    libicu-dev \
    libpq-dev \
    supervisor \
    cron \
    nano \
    vim \
    procps \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install \
        pdo_mysql \
        mysqli \
        mbstring \
        zip \
        exif \
        pcntl \
        bcmath \
        intl \
        gd

# Install Redis Extension
RUN pecl install redis \
    && docker-php-ext-enable redis

# Install Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Set Working Directory
WORKDIR /var/www

# Copy Project
COPY . .

# Install Dependencies
RUN composer install --no-interaction --prefer-dist --optimize-autoloader

# Permissions
RUN chown -R www-data:www-data /var/www \
    && chmod -R 775 storage bootstrap/cache

EXPOSE 9000

CMD ["php-fpm"]
```

## Build Test
```bash
docker build -t laravel10-app .
```

## docker-compose.yml
```bash
version: "3.9"

services:

  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: laravel-app
    restart: unless-stopped
    working_dir: /var/www
    volumes:
      - ./:/var/www
    depends_on:
      - mysql
      - redis
    networks:
      - laravel-network

  nginx:
    image: nginx:latest
    container_name: laravel-nginx
    restart: unless-stopped
    ports:
      - "80:80"
    volumes:
      - ./:/var/www
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app
    networks:
      - laravel-network

  mysql:
    image: mysql:8.0
    container_name: laravel-mysql
    restart: unless-stopped
    ports:
      - "3306:3306"
    environment:
      MYSQL_DATABASE: laravel
      MYSQL_USER: laravel
      MYSQL_PASSWORD: password
      MYSQL_ROOT_PASSWORD: root
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - laravel-network

  redis:
    image: redis:7-alpine
    container_name: laravel-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - laravel-network

  supervisor:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: laravel-supervisor
    restart: unless-stopped
    working_dir: /var/www
    command: ["/usr/bin/supervisord", "-c", "/etc/supervisor/supervisord.conf"]
    volumes:
      - ./:/var/www
      - ./docker/supervisor/supervisord.conf:/etc/supervisor/supervisord.conf
    depends_on:
      - app
      - redis
    networks:
      - laravel-network

  scheduler:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: laravel-scheduler
    restart: unless-stopped
    working_dir: /var/www
    command: php artisan schedule:work
    volumes:
      - ./:/var/www
    depends_on:
      - app
    networks:
      - laravel-network

  queue:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: laravel-queue
    restart: unless-stopped
    working_dir: /var/www
    command: php artisan queue:work --tries=3 --timeout=90
    volumes:
      - ./:/var/www
    depends_on:
      - app
      - redis
    networks:
      - laravel-network

  composer:
    image: composer:2
    container_name: laravel-composer
    working_dir: /app
    volumes:
      - ./:/app

  node:
    image: node:22-alpine
    container_name: laravel-node
    working_dir: /app
    volumes:
      - ./:/app

  mailpit:
    image: axllent/mailpit
    container_name: laravel-mailpit
    restart: unless-stopped
    ports:
      - "1025:1025"
      - "8025:8025"
    networks:
      - laravel-network

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: laravel-phpmyadmin
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    depends_on:
      - mysql
    networks:
      - laravel-network

volumes:
  mysql-data:
  redis-data:

networks:
  laravel-network:
    driver: bridge
```

## Docker Compose Validate
```bash
docker compose config
```

## Build Containers
```bash
docker compose build
```

## Start Containers
```bash
docker compose up -d
```

## Running Containers Check
```bash
docker ps
```

## My current container list

- laravel-app
- laravel-nginx
- laravel-mysql
- laravel-redis
- laravel-supervisor
- laravel-scheduler
- laravel-queue
- laravel-mailpit
- laravel-phpmyadmin

## Nginx Configuration
```bash
touch docker/nginx/default.conf
```
## docker/nginx/default.conf
```bash
server {
    listen 80;
    server_name localhost;

    root /var/www/public;
    index index.php index.html;

    charset utf-8;

    client_max_body_size 100M;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico {
        access_log off;
        log_not_found off;
    }

    location = /robots.txt {
        access_log off;
        log_not_found off;
    }

    error_page 404 /index.php;

    location ~ \.php$ {
        try_files $uri =404;

        fastcgi_split_path_info ^(.+\.php)(/.+)$;

        fastcgi_pass app:9000;

        fastcgi_index index.php;

        include fastcgi_params;

        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $realpath_root;

        fastcgi_intercept_errors off;

        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 16k;
    }

    location ~ /\. {
        deny all;
    }
}
```
## Configuration Check
```bash
docker compose exec nginx nginx -t
```
Expected Output:
```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

## Restart Nginx
```bash
docker compose restart nginx
```

## Logs Check
```bash
docker compose logs -f nginx
```

## Create Files
```bash
touch docker/php/php.ini
touch docker/php/www.conf
```

## docker/php/php.ini
```bash
[PHP]

memory_limit=512M

max_execution_time=300

max_input_time=300

max_input_vars=5000

post_max_size=100M

upload_max_filesize=100M

default_socket_timeout=300

date.timezone=Asia/Dhaka

display_errors=Off

display_startup_errors=Off

log_errors=On

error_reporting=E_ALL

expose_php=Off

cgi.fix_pathinfo=0

realpath_cache_size=4096K

realpath_cache_ttl=600

opcache.enable=1

opcache.enable_cli=1

opcache.memory_consumption=256

opcache.interned_strings_buffer=16

opcache.max_accelerated_files=20000

opcache.validate_timestamps=1

opcache.revalidate_freq=2
```

## docker/php/www.conf
```bash
[www]

user=www-data

group=www-data

listen=9000

listen.owner=www-data

listen.group=www-data

pm=dynamic

pm.max_children=20

pm.start_servers=4

pm.min_spare_servers=2

pm.max_spare_servers=6

pm.max_requests=500

clear_env=no

catch_workers_output=yes
```

## Update Dockerfile
Enter this file in Dockerfile bellow COPY . .
```bash
COPY docker/php/php.ini /usr/local/etc/php/conf.d/custom.ini

COPY docker/php/www.conf /usr/local/etc/php-fpm.d/www.conf
```

## Rebuild Image
```bash
docker compose build --no-cache
```

## Restart
```bash
docker compose up -d
```

## Verify PHP Settings

```bash
docker compose exec app php -i | grep memory_limit
docker compose exec app php -i | grep upload_max_filesize
docker compose exec app php -i | grep opcache.enable
```

## Supervisor Configuration
Create Files
```bash
touch docker/supervisor/supervisord.conf
touch docker/supervisor/laravel-worker.conf
```

## docker/supervisor/supervisord.conf
```bash
[unix_http_server]
file=/var/run/supervisor.sock
chmod=0700

[supervisord]
nodaemon=true
logfile=/var/log/supervisor/supervisord.log
pidfile=/var/run/supervisord.pid

[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///var/run/supervisor.sock

[program:laravel-worker]
command=php /var/www/artisan queue:work --tries=3 --timeout=90
directory=/var/www
autostart=true
autorestart=true
user=www-data
stdout_logfile=/var/www/storage/logs/worker.log
stderr_logfile=/var/www/storage/logs/worker-error.log
```

## docker/supervisor/laravel-worker.conf
```bash
[program:laravel-worker]

process_name=%(program_name)s_%(process_num)02d

command=php /var/www/artisan queue:work redis --sleep=3 --tries=3 --timeout=90

autostart=true
autorestart=true
stopasgroup=true
killasgroup=true

numprocs=2

user=www-data

redirect_stderr=true

stdout_logfile=/var/www/storage/logs/worker.log

stopwaitsecs=3600
```

## Dockerfile Update
Enter this file in Dockerfile bellow COPY . .
```bash
COPY docker/supervisor/supervisord.conf /etc/supervisor/supervisord.conf

COPY docker/supervisor/laravel-worker.conf /etc/supervisor/conf.d/laravel-worker.conf
```

## Rebuild Image
```bash
docker compose build --no-cache
```

## Start Containers
```bash
docker compose up -d
```

## Supervisor Status
```bash
docker compose exec supervisor supervisorctl status
```
Expected Output:
```text
laravel-worker:laravel-worker_00   RUNNING
laravel-worker:laravel-worker_01   RUNNING
```

## Worker Log
```bash
docker compose exec supervisor tail -f storage/logs/worker.log
```

## Restart Worker
```bash
docker compose exec supervisor supervisorctl restart all
```

## Stop Worker
```bash
docker compose exec supervisor supervisorctl stop all
```

# Docker Health Check

## App Health Check Script
Create files
```bash
mkdir -p docker/healthcheck

touch docker/healthcheck/app.sh
```

## docker/healthcheck/app.sh
```bash
#!/bin/sh

php artisan about >/dev/null 2>&1

if [ $? -eq 0 ]; then
    exit 0
fi

exit 1
```

## Set Permission
```bash
chmod +x docker/healthcheck/app.sh
```

## Dockerfile Update
Add in Dockerfile
```bash
COPY docker/healthcheck/app.sh /usr/local/bin/app-healthcheck

RUN chmod +x /usr/local/bin/app-healthcheck
```

## App Health Check 
docker-compose.yml
```bash
app:
  healthcheck:
    test: ["CMD", "app-healthcheck"]
    interval: 30s
    timeout: 10s
    retries: 3
    start_period: 30s
```

## MySQL Health Check
docker-compose.yml
```bash
mysql:
  healthcheck:
    test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-proot"]
    interval: 20s
    timeout: 5s
    retries: 5
```

## Redis Health Check
docker-compose.yml
```bash
redis:
  healthcheck:
    test: ["CMD", "redis-cli", "ping"]
    interval: 20s
    timeout: 5s
    retries: 5
```

## Nginx Health Check
docker-compose.yml
```bash
nginx:
  healthcheck:
    test: ["CMD", "wget", "--spider", "-q", "http://localhost"]
    interval: 30s
    timeout: 5s
    retries: 3
```

## Rebuild
```bash
docker compose build --no-cache
```

## Restart
```bash
docker compose up -d
```

# Laravel Scheduler

## docker-compose.yml Update
```bash
scheduler:
  build:
    context: .
    dockerfile: Dockerfile
  container_name: laravel-scheduler
  restart: unless-stopped
  working_dir: /var/www
  command: php artisan schedule:work
  volumes:
    - ./:/var/www
  depends_on:
    - app
    - mysql
    - redis
  networks:
    - laravel-network
```

## Check Schedule List
```bash
docker compose exec app php artisan schedule:list
```

## Test Scheduler
```bash
docker compose exec app php artisan schedule:run
```

## Scheduler Logs
```bash
docker compose logs -f scheduler
```

## Restart Scheduler
```bash
docker compose restart scheduler
```

# Laravel Horizon

## Install Horizon
```bash
docker compose exec app composer require laravel/horizon
```

## Install Horizon Files
```bash
docker compose exec app php artisan horizon:install
```

## Publish Configuration
```bash
docker compose exec app php artisan vendor:publish --provider="Laravel\Horizon\HorizonServiceProvider"
```

## Update .env.docker
```bash
QUEUE_CONNECTION=redis
HORIZON_PREFIX=laravel_horizon
```

## Create Horizon Supervisor Config
```bash
touch docker/supervisor/horizon.conf
```

## docker/supervisor/horizon.conf
```bash
[program:horizon]

process_name=%(program_name)s

command=php /var/www/artisan horizon

autostart=true

autorestart=true

user=www-data

redirect_stderr=true

stdout_logfile=/var/www/storage/logs/horizon.log

stopwaitsecs=3600
```

## Dockerfile Update
Add in Dockerfile
```bash
COPY docker/supervisor/horizon.conf /etc/supervisor/conf.d/horizon.conf
```

## Rebuild
```bash
docker compose build --no-cache
```

## Restart
```bash
docker compose up -d
```

## Check Supervisor
```bash
docker compose exec supervisor supervisorctl status
```

## Open Horizon Dashboard
```text
http://localhost/horizon
```

## Test Queue
```bash
docker compose exec app php artisan queue:monitor redis:default
```

# Laravel Cache Optimization

## Clear Existing Cache
```bash
docker compose exec app php artisan optimize:clear
```

## Create Config Cache
```bash
docker compose exec app php artisan config:cache
```

## Create Route Cache
```bash
docker compose exec app php artisan route:cache
```

## Create View Cache
```bash
docker compose exec app php artisan view:cache
```

## Create Event Cache
```bash
docker compose exec app php artisan event:cache
```

## Optimize Laravel
```bash
docker compose exec app php artisan optimize
```

## Check Configuration
```bash
docker compose exec app php artisan about
```

## Deployment Sequence
```bash
docker compose exec app php artisan optimize:clear

docker compose exec app composer install --no-dev --optimize-autoloader

docker compose exec app php artisan migrate --force

docker compose exec app php artisan optimize
```

# Production Logging & Log Rotation

## .env.docker Update
```bash
LOG_CHANNEL=daily
LOG_STACK=daily
LOG_LEVEL=error
LOG_DEPRECATIONS_CHANNEL=null
```

## config/logging.php
```bash
'daily' => [
    'driver' => 'daily',
    'path' => storage_path('logs/laravel.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'days' => 14,
],
```

## Supervisor Log Update
docker/supervisor/laravel-worker.conf
```bash
stdout_logfile=/var/www/storage/logs/worker.log
stdout_logfile_maxbytes=20MB
stdout_logfile_backups=5

redirect_stderr=true
```

## Storage Permission
```bash
docker compose exec app chown -R www-data:www-data storage

docker compose exec app chmod -R 775 storage
```

## Laravel Log Test
```bash
docker compose exec app php artisan tinker
Log::error('Docker logging test');
exit
```

## Check Laravel Log
```bash
docker compose exec app tail -f storage/logs/laravel.log
```

## Check Docker Logs
App Container:
```bash
docker compose logs -f app
```

Nginx:
```bash
docker compose logs -f nginx
```

MySQL:
```bash
docker compose logs -f mysql
```

Redis:
```bash
docker compose logs -f redis
```

Supervisor:
```bash
docker compose logs -f supervisor
```

## Container Resource Usage
```bash
docker stats
```

## Disk Usage
```bash
docker system df
```

## Clean Unused Resources
```bash
docker system prune -f
```

## Clean Unused Images
```bash
docker image prune -a
```

# Production Security Hardening

## Create Non-Root User
Add in Dockerfile
```bash
RUN groupadd -g 1000 laravel && \
    useradd -u 1000 -g laravel -ms /bin/bash laravel

RUN chown -R laravel:laravel /var/www

USER laravel
```
## File Permission
```bash
docker compose exec app chmod -R 755 /var/www

docker compose exec app chmod -R 775 storage bootstrap/cache

docker compose exec app chown -R www-data:www-data storage bootstrap/cache
```

## Hide PHP Version
```bash
expose_php=Off
```

## Disable Dangerous PHP Functions
docker/php/php.ini
```bash
disable_functions=exec,passthru,shell_exec,system,popen,proc_open
```

## Nginx Security Headers
docker/nginx/default.conf
```bash
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header X-XSS-Protection "1; mode=block" always;
```

## Deny Sensitive Files
docker/nginx/default.conf
```bash
location ~ /\.(env|git) {
    deny all;
}

location ~* \.(log|sql)$ {
    deny all;
}
```

## Limit Upload Size
```bash
client_max_body_size 20M;
```

## Hide Nginx Version
docker/nginx/default.conf
```bash
server_tokens off;
```

## Restart
```bash
docker compose build --no-cache

docker compose up -d
```

## Verify
```bash
curl -I http://localhost
```

# Production Performance Tuning

## PHP-FPM Optimization
docker/php/www.conf
```bash
pm=dynamic

pm.max_children=30

pm.start_servers=6

pm.min_spare_servers=4

pm.max_spare_servers=10

pm.max_requests=500
```
PHP-FPM Process Check:
```bash
docker compose exec app ps aux
```

## Enable OPcache
docker/php/php.ini
```bash
opcache.enable=1
opcache.enable_cli=1

opcache.memory_consumption=256

opcache.interned_strings_buffer=16

opcache.max_accelerated_files=20000

opcache.validate_timestamps=0

opcache.revalidate_freq=0

opcache.save_comments=1

opcache.fast_shutdown=1
```

Not: if you use opcache.validate_timestamps=0
```bash
docker compose restart app
```

## Nginx Optimization
docker/nginx/default.conf
```bash
sendfile on;

tcp_nopush on;

tcp_nodelay on;

keepalive_timeout 65;

types_hash_max_size 4096;

client_body_buffer_size 128k;
```
Restart
```bash
docker compose restart nginx
```

## MySQL Optimization
docker/mysql/my.cnf
```bash
[mysqld]

max_connections=300

innodb_buffer_pool_size=512M

innodb_log_file_size=128M

innodb_flush_log_at_trx_commit=1

max_allowed_packet=64M
```

docker-compose.yml
```bash
mysql:
  volumes:
    - ./docker/mysql/my.cnf:/etc/mysql/conf.d/my.cnf
```

Restart:
```bash
docker compose restart mysql
```

## Redis Optimization
docker-compose.yml
```bash
redis:
  command: >
    redis-server
    --appendonly yes
    --maxmemory 256mb
    --maxmemory-policy allkeys-lru
```

Restart:
```bash
docker compose restart redis
```

## Docker Resource Limits
```bash
app:
  mem_limit: 1g
  cpus: 2.0

mysql:
  mem_limit: 1g
  cpus: 2.0

redis:
  mem_limit: 512m
  cpus: 1.0
```

## Composer Optimization
```bash
docker compose exec app composer install \
    --no-dev \
    --prefer-dist \
    --optimize-autoloader
```

## Laravel Cache
```bash
docker compose exec app php artisan optimize
```

## Benchmark
```bash
ab -n 1000 -c 50 http://localhost/
```

# Production Backup & Restore Strategy

## Backup Directory
Create Backup Folder in Host Machine
```bash
mkdir -p backups/mysql
mkdir -p backups/storage
mkdir -p backups/env
```
## MySQL Backup
Database Backup:
```bash
docker compose exec mysql \
mysqldump -uroot -proot laravel \
> backups/mysql/laravel_$(date +%F_%H-%M-%S).sql
```

All Database Backup:
```bash
docker compose exec mysql \
mysqldump -uroot -proot --all-databases \
> backups/mysql/all-database_$(date +%F_%H-%M-%S).sql
```

## MySQL Restore
```bash
cat backups/mysql/laravel.sql | docker compose exec -T mysql \
mysql -uroot -proot laravel
```

## Laravel Storage Backup
```bash
tar -czf backups/storage/storage_$(date +%F_%H-%M-%S).tar.gz storage
```
Restore:
```bash
tar -xzf backups/storage/storage.tar.gz
```

## Environment Backup
```bash
cp .env backups/env/.env.$(date +%F_%H-%M-%S)
```

## Redis Persistence
docker-compose.yml
```bash
redis:
  volumes:
    - redis-data:/data
```

Redis Command:
```bash
command: >
  redis-server
  --appendonly yes
  --save 60 1000
```

## Volume Backup
MySQL Volume:
```bash
docker run --rm \
-v laravel_mysql-data:/volume \
-v $(pwd)/backups:/backup \
busybox \
tar czf /backup/mysql-volume.tar.gz /volume
```

Redis Volume:
```bash
docker run --rm \
-v laravel_redis-data:/volume \
-v $(pwd)/backups:/backup \
busybox \
tar czf /backup/redis-volume.tar.gz /volume
```

## Automated Backup Script
backup.sh
```bash
#!/bin/bash

DATE=$(date +%F_%H-%M-%S)

mkdir -p backups/mysql

docker compose exec -T mysql \
mysqldump -uroot -proot laravel \
> backups/mysql/laravel_$DATE.sql
```

Permission:
```bash
chmod +x backup.sh
```

Run:
```bash
./backup.sh
```

## Cron Job
```bash
crontab -e
0 2 * * * /path/to/project/backup.sh
```

## Verify Backup
```bash
ls backups/mysql
```

# Production Monitoring & Alerting

## Create Directory
```bash
mkdir -p monitoring/prometheus
mkdir -p monitoring/grafana
mkdir -p monitoring/alertmanager
```

## Monitoring Network
docker-compose.yml
```bash
networks:
  monitoring:
    driver: bridge
```

## Prometheus Service
docker-compose.yml
```bash
prometheus:
  image: prom/prometheus:latest
  container_name: prometheus
  restart: unless-stopped
  ports:
    - "9090:9090"
  volumes:
    - ./monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
  networks:
    - monitoring
```

## Grafana Service
docker-compose.yml
```bash
grafana:
  image: grafana/grafana:latest
  container_name: grafana
  restart: unless-stopped
  ports:
    - "3000:3000"
  volumes:
    - grafana-data:/var/lib/grafana
  networks:
    - monitoring
```

## cAdvisor
docker-compose.yml
```bash
cadvisor:
  image: gcr.io/cadvisor/cadvisor:latest
  container_name: cadvisor
  restart: unless-stopped
  ports:
    - "8081:8080"
  volumes:
    - /:/rootfs:ro
    - /var/run:/var/run:ro
    - /sys:/sys:ro
    - /var/lib/docker:/var/lib/docker:ro
  networks:
    - monitoring
```

## Node Exporter
```bash
node-exporter:
  image: prom/node-exporter:latest
  container_name: node-exporter
  restart: unless-stopped
  ports:
    - "9100:9100"
  networks:
    - monitoring
```

## Alertmanager
```bash
alertmanager:
  image: prom/alertmanager:latest
  container_name: alertmanager
  restart: unless-stopped
  ports:
    - "9093:9093"
  networks:
    - monitoring
```

## Start Monitoring Stack
```bash
docker compose up -d prometheus grafana cadvisor node-exporter alertmanager
```

## Check Running Containers
```bash
docker ps
```

## Access Dashboard
Prometheus:
```bash
http://localhost:9090
```

Grafana:
```bash
http://localhost:3000
```

>Grafana Default Login:
```bash
Username: admin

Password: admin
```

cAdvisor:
```bash
http://localhost:8081
```

Alertmanager:
```bash
http://localhost:9093
```

## Check Resource Usage
```bash
docker stats
```

# Production CI/CD with GitHub Actions

## CI/CD Flow
```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Actions
    │
    ├── Checkout Code
    ├── Build Docker Image
    ├── Run Tests
    ├── Push Docker Image (Docker Hub)
    ├── SSH to EC2
    ├── Pull Latest Image
    ├── Run Migration
    ├── Clear Cache
    ├── Restart Containers
    └── Health Check
```
## Create Workflow
```bash
mkdir -p .github/workflows
```

## Create Workflow File
```bash
touch .github/workflows/deploy.yml
```

## GitHub Secrets
GitHub Repository → Settings → Secrets and Variables → Actions
```text
DOCKERHUB_USERNAME

DOCKERHUB_TOKEN

HOST

PORT

USERNAME

SSH_PRIVATE_KEY

APP_PATH
```

## Docker Login Test
```bash
docker login
```

## Build Image
```bash
docker compose build
```

## Push Image
```bash
docker tag laravel-app your-dockerhub/laravel-app:latest

docker push your-dockerhub/laravel-app:latest
```

## EC2 Login
```bash
ssh .pem ubuntu@YOUR_SERVER_IP
```

## Pull Latest Image
```bash
docker compose pull
```

## Recreate Containers
```bash
docker compose up -d --remove-orphans
```

## Run Migration
```bash
docker compose exec app php artisan migrate --force
```

## Optimize Laravel
```bash
docker compose exec app php artisan optimize

docker compose exec app php artisan horizon:terminate
```

## Health Check
```bash
docker compose ps
```

## Rollback
```bash
docker pull your-dockerhub/laravel-app:previous

docker compose up -d
```

## Verify Deployment
```bash
docker compose logs -f app
docker compose logs -f nginx
```

# AWS Production Deployment (EC2 + Docker + Nginx + SSL + Cloudflare)
## Architecture
```text
Internet
     │
Cloudflare
     │
     ▼
AWS EC2
     │
     ▼
Nginx
     │
     ▼
Docker Containers
     │
 ┌────┴────┐
 │         │
PHP      Redis
 │
MySQL
```

## Connect EC2
```bash
ssh -i laravel.pem ubuntu@YOUR_SERVER_IP
```

## Update Server
```bash
sudo apt update

sudo apt upgrade -y
```

## Install Docker
```bash
curl -fsSL https://get.docker.com | sh
```

## Install Docker Compose
```bash
sudo apt install docker-compose-plugin -y
```
Verify:
```bash
docker compose version
```
## Add User to Docker Group
```bash
sudo usermod -aG docker ubuntu
```
Logout:
```bash
exit
```
Login agin:
```bash
ssh -i laravel.pem ubuntu@YOUR_SERVER_IP
```

## Clone Project
```bash
git clone YOUR_GITHUB_REPOSITORY

cd YOUR_PROJECT
```

## Environment
```bash
cp .env.example .env
```
Generate Key:
```bash
docker compose run --rm app php artisan key:generate
```

## Build
```bash
docker compose build
```

## Start
```bash
docker compose up -d
```

## Migration
```bash
docker compose exec app php artisan migrate --force
```

## Optimize
```bash
docker compose exec app php artisan optimize
```

## Open Firewall (UFW)

```bash
sudo ufw allow OpenSSH

sudo ufw allow 80

sudo ufw allow 443

sudo ufw enable
```

## AWS Security Group
Inbound Rules:
```text
SSH    22
HTTP   80
HTTPS  443
```

## Domain Configuration
DNS Record:
```text
Type : A

Host : @

Value : YOUR_EC2_PUBLIC_IP
```

WWW:
```text
Type : A

Host : www

Value : YOUR_EC2_PUBLIC_IP
```

## Install Certbot
```bash
sudo apt install certbot -y
```
## Generate SSL
```bash
sudo certbot certonly --standalone \
-d example.com \
-d www.example.com
```






