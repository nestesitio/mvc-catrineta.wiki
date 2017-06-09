# Initial setup

## Git clone

1. Git clone your project
git clone https://github.com/nestesitio/mvc-catrineta.git catrineta/

## Virtual host

2. Create apache conf file in /etc/apache2/sites-available/
$ sudo vim 001-catrineta.conf

`<VirtualHost *:80>`

    `ServerName catrineta.intra`

    `DocumentRoot "/var/www/catrineta/public"`
    `DirectoryIndex index.php`

    `ErrorLog /var/www/catrineta/logs/error.log`
    `CustomLog /var/www/catrineta/logs/access.log combined`
    `ServerAdmin webmaster@localhost`

    `<directory "/var/www/catrineta/public">`
        `Options FollowSymlinks`
        `AllowOverride All`
        `Allow from All`
    `</directory>`

`</VirtualHost>`

3. Create alias for conf
$ sudo a2ensite 001-catrineta.conf 

4. Create dns
$ sudo vim /etc/hosts 
127.0.1.1	catrineta.intra

5. Restart apache
$ sudo service apache2 reload
