# Centos7-PHP-multi-version

###### First install epel repo
```
yum install epel-release yum-utils
yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm
```

###### Install php version 7.2
```
yum-config-manager --enable remi-php72
yum install php php-common php-fpm
yum install php-mysql php-pecl-memcache php-pecl-memcached php-gd php-mbstring php-mcrypt php-xml php-pecl-apc php-cli php-pear php-pdo
```

###### Test version
php -v

######  Install another version
```
yum install php70 php70-php-common php70-php-fpm
yum install php70-php-mysql php70-php-pecl-memcache php70-php-pecl-memcached php70-php-gd php70-php-mbstring php70-php-mcrypt php70-php-xml php70-php-pecl-apc php70-php-cli php70-php-pear php70-php-pdo
```

######  change listen port
Change one of php-fpm listening port to 9001
```
vim /etc/php-fpm.d/www.conf
```
Or
```
vim /etc/opt/remi/php70/php-fpm.d/www.conf
```

###### Start service
```
systemctl start php-fpm
systemctl start php70-php-fpm
```

###### Enable service
```
systemctl enable php-fpm
systemctl enable php70-php-fpm
```
