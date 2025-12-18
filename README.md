# Laravel Installation Guide on Ubuntu Server

## Introduction

Laravel is an open-source PHP framework that provides a comprehensive set of tools and resources to build modern PHP applications. With a complete ecosystem leveraging its built-in features, Laravel's popularity has grown rapidly, with many developers adopting it as their framework of choice for streamlined development processes.

In production environments worldwide, Laravel on the LEMP stack processes millions of requests daily with response times averaging 50-200ms for dynamic content. The combination delivers measurably superior performance: Nginx handles 10,000+ concurrent connections using just 2.5MB RAM per connection, while Laravel's optimized caching can reduce database queries by 80-95% in typical applications.

This comprehensive guide walks you through installing and configuring a Laravel application on Ubuntu using the LEMP stack (Linux, Nginx, MySQL, PHP).

---

## Prerequisites

To complete this guide, you'll need an Ubuntu server with the following components already configured:

### System Requirements

- **Operating System:** Ubuntu server (works with all current LTS and stable releases)
- **Memory:** Minimum 2GB RAM (2GB for production; 4GB+ for high-traffic sites)
- **Storage:** Minimum 15GB disk space (Laravel ~300MB, dependencies ~500MB, plus your application data. Use 20GB+ if storing user uploads or logs)
- **Access:** Root or sudo access

---

## Installation Steps Overview

1. [Install & setup the MySQL database server](#step-1-install--setup-mysql-database-server)
2. [Install PHP and its packages](#step-2-install-php-and-required-packages)
3. [Install Composer](#step-3-install-composer)
4. [Download the project source code using Git](#step-4-download-project-source-code-using-git)
5. [Install Nginx & setup a virtual host](#step-5-install-nginx--setup-virtual-host)
6. [Setup SSL certificate to enable HTTPS with Certbot](#step-6-setup-ssl-certificate-with-certbot)

---

## Step 1: Install & Setup MySQL Database Server

### Update server packages

```bash
sudo apt update
```

### Install MySQL server

```bash
sudo apt install -y mysql-server
```

**Note:** The `-y` flag skips the confirmation message.

### Test the MySQL installation

```bash
sudo mysql
```

If you see `mysql>`, the server is working correctly.

### Create database and user

Create a new database:

```sql
CREATE DATABASE laravel_project;
```

Create a new user:

```sql
CREATE USER 'your_user'@'%' IDENTIFIED BY 'your_secure_password_here';
```

Grant privileges to the user:

```sql
GRANT ALL PRIVILEGES ON laravel_project.* TO 'your_user'@'%';
```

**Note:** Granting all privileges is not recommended for production. In production environments, grant only the required permissions.

Clear the privilege cache:

```sql
FLUSH PRIVILEGES;
```

Exit MySQL:

```sql
EXIT;
```

---

## Step 2: Install PHP and Required Packages

### Add PHP repository

```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

### Install PHP 8.4 with PHP-FPM

```bash
sudo apt install -y php8.4-fpm php8.4
```

### Verify PHP installation

```bash
php -v
```

### Install required PHP extensions for Laravel

```bash
sudo apt install -y php8.4-mysql \
    php8.4-mbstring \
    php8.4-bcmath \
    php8.4-gd \
    php8.4-zip \
    php8.4-xml \
    php8.4-curl
```

---

## Step 3: Install Composer

### Download and verify Composer

These commands from the official Composer documentation will download Composer and verify the installation:

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'c8b085408188070d5f52bcfe4ecfbee5f727afa458b2573b8eaaf77b3419b0bf2768dc67c86944da1544f06fa544fd47') { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

### Make Composer globally available

```bash
sudo mv composer.phar /usr/local/bin/composer
```

---

## Step 4: Download Project Source Code Using Git

### Generate GitHub Personal Access Token

For private repositories (recommended), create a personal access token:

1. Go to GitHub Settings
2. Navigate to **Developer settings** → **Personal access tokens** → **Tokens (classic)**
3. Click **Generate new token (classic)**
4. Grant **repo** permissions (this will check secondary permissions automatically)
5. Click **Generate token**
6. **Save the token immediately** - it won't be shown again!

### Clone the repository

Clone your Laravel project:

```bash
git clone https://github.com/my-user/laravel-project.git
```

When prompted, enter your GitHub username and the personal access token as the password.

### Install project dependencies

Navigate to the project directory:

```bash
cd laravel-project
```

Install Composer packages:

```bash
sudo composer install
```

Copy environment variables and edit the database connection:

```bash
sudo cp .env.example .env
```

### Test the project

Run the Laravel development server:

```bash
sudo php artisan serve --host=0.0.0.0
```

Open a browser and navigate to:

```
http://123.456.789:8000
```

Replace `123.456.789` with your server's IP address. You should see your Laravel project running.

---

## Step 5: Install Nginx & Setup Virtual Host

### Install Nginx

```bash
sudo apt install -y nginx
```

### Create Nginx configuration file

Navigate to the Nginx configuration directory:

```bash
cd /etc/nginx/sites-available
```

Create a new configuration file:

```bash
sudo nano laravel-project
```

### Add the following configuration

```nginx
server {
    listen 80;
    server_name 123.456.789; # Replace with your IP or domain
    root /var/www/laravel-project/public;

    index index.html index.htm index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.4-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

Press `CTRL+X`, then `Y` to save the file.

### Enable the site

Create a symbolic link to enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/laravel-project /etc/nginx/sites-enabled/
```

### Test and reload Nginx

Test the configuration:

```bash
sudo nginx -t
```

If the test passes, reload Nginx:

```bash
sudo systemctl reload nginx
```

### Move the project folder

move the project folder to /var/www folder:

```bash
cd /root
sudo mv laravel-project /var/www/
```

### Set correct permissions

```bash
cd /var/www/laravel-project
sudo chown -R www-data:www-data bootstrap storage
sudo chmod -R 775 bootstrap storage
```

Your Laravel project should now be accessible at `http://123.456.789` (port 80).

---

## Step 6: Setup SSL Certificate with Certbot

**Prerequisite:** You must have a domain name pointing to your server.

### Install Certbot

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

### Update Nginx configuration with domain

Edit the Nginx configuration file:

```bash
sudo nano /etc/nginx/sites-available/laravel-project
```

Update the `server_name` directive:

```nginx
server {
    listen 80;
    server_name my-domain.com; # Update this line with your domain
    root /var/www/laravel-project/public;
    # ... rest of configuration
}
```

### Reload Nginx

```bash
sudo systemctl reload nginx
```

### Generate SSL certificate

```bash
sudo certbot --nginx -d my-domain.com
```

Follow the prompts to complete the SSL certificate installation.

### Verify the configuration

Check the updated Nginx configuration:

```bash
cat /etc/nginx/sites-available/laravel-project
```

Reload Nginx one final time:

```bash
sudo systemctl reload nginx
```

Your Laravel application should now be accessible via HTTPS at `https://my-domain.com`.

---

## Conclusion

You have successfully installed and configured a Laravel application on Ubuntu using the LEMP stack with SSL encryption. Your application is now ready for production use.