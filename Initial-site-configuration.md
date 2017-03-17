# Initial setup
## Virtual host

Create apache conf file in /etc/apache2/sites-available/
sudo vim 001-catrineta.conf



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

