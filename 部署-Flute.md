# Flute 部署说明

以下步骤，请按您的实际服务器环境决定...

- 是否使用 `sudo` 命令
- 修改防火墙设定
- 是否需要安装 PHP 7.0, Nginx, SQLite

本流程已在 Ubuntu 16.04 中测试可用。

### 下载 Flute 并安装

通过如下命令下载最新源代码，这里以下载至`/srv/www` 为例：

```
mkdir /srv/www
cd /srv/www
git clone https://github.com/polymolt/flute.git
```

```
cd flute
```

在 `flute/database` 中创建 sqlite 数据库文件：

```
touch database/database.sqlite
```

安装依赖：

```
apt-get install php-mbstring php-pear php-sqlite3
pecl install scrypt | echo extension=scrypt.so >> /etc/php/7.0/fpm/php.ini
curl -sS https://getcomposer.org/installer | php
php composer.phar install
```

复制配置文件，并按需配置：

```
cp .env.example .env
nano .env
```

修改文件权限

```
chown -R www-data:www-data /srv/www/flute
find /srv/www/flute -type f -exec chmod 644 {} \;
find /srv/www/flute -type d -exec chmod 755 {} \;
chmod -R u+rwx storage bootstrap/cache
```

初始化：

```
php artisan key:generate
php artisan migrate
```

### 配置服务器

这里以 Ubuntu / Nginx 为例（请PR Apache 配置指南），请确保已预先安装。

首先为 Flute 创建配置文件（用你的域名替换 `exmaple.com`）：

```
cd /etc/nginx
nano sites-available/example.com
```

在编辑器中填入如下配置信息（用你的域名替换 `exmaple.com`）：

```
server {
        listen 80;
        server_name example.com;
        index index.html index.htm index.php;

        root /srv/www/flute/public;

        location / {
                try_files $uri $uri/ /index.php$is_args$args;
        }

        location ~ \.php$ {
                include snippets/fastcgi-php.conf;

        #       # With php7.0-cgi alone:
        #       fastcgi_pass 127.0.0.1:9000;
        #       # With php7.0-fpm:
                fastcgi_pass unix:/run/php/php7.0-fpm.sock;
        }
}
```

保存后，启用配置文件（用你的域名替换 `exmaple.com`）：
`ln sites-available/example.com sites-enabled/example.com`

接下来的步骤需要先确保域名 DNS 已正确绑定到服务器 IP。

在重启 Nginx 前，设置 HTTPS（非常必要）：

```
apt-get update
apt-get install software-properties-common
add-apt-repository ppa:certbot/certbot
apt-get update
apt-get install python-certbot-nginx 
certbot --nginx
```

按照 certbot 界面提示来获得证书并启用 HTTPS。注意，certbot 的 HTTPS 自动配置不是最佳实践！

最后，重启 Nginx，站点站点即可运行。

`service nginx restart`

定期更新 Flute 和 HTTPS 证书：

```
cd /srv/www/flute
git pull
php artisan migrate
certbot renew
```