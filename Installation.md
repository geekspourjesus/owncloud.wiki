**NOTE:** Sucessfully tested with roundcube 0.7, fully supported in 0.8 and 0.9 series, for roundcube 1.0  currently are not supported. See [#202](https://github.com/hypery2k/owncloud/issues/202) for status.
The roundcube app needs a running RoundCube Mail and OwnCloud server!

## RoundCube
1. Enable RoundCube Mail App: Apps > RoundCube Mail [3rd party] > Enable
2. type your roundcubedir in the administrator-settings (e.g. /mail, relative to the webserver root directory)
![Configuring the roundcube installation path](https://github.com/hypery2k/owncloud/raw/master/src/site/images/roundcube_adminSettings.png)
For example if you're using https://domain.net/owncloud and https://domain.net/mail, just enter mail here

3. optional type encryptionstrings (your mailuser and password will be crypted)
4. type your mail-username and mail-password in your personal settings
![Configuring your email account settings](https://github.com/hypery2k/owncloud/raw/master/src/site/images/roundcube_userSettings.png)

5.The server-www folder structure should be /var/www/owncloud/ (Owncloud-Installation) and /var/www/mail/ (Roundcube Installation). So then you enter /mail/ in the app  preferences

6. If your using roundcube on another server you must the feature must redirect it via a proxy redirect, see http://stuf.ro/internal-redirect-to-external-url-in-apache/ You need to setup a proxy for this, because due to security reasons, see http://javascript.about.com/od/reference/a/frame3.htm 
http://blog.chromium.org/2008/12/security-in-depth-local-web-pages.html 
https://groups.google.com/forum/#!msg/google-web-toolkit/MbVNus3h5QY/ftTgPdfM7r0J
See [issue #33](https://github.com/hypery2k/owncloud/issues/33) for more details

7. Ensure, that the following config for roundcube (main.inc.php):
```
$rcmail_config['ip_check'] = false;
...
// X-Frame-Options HTTP header value sent to prevent from Clickjacking.
// Possible values: sameorigin|deny. Set to false in order to disable sending them
$rcmail_config['x_frame_options'] = false;
```


8. Enjoy it or send me your bug to https://github.com/hypery2k/owncloud

## Webserver configuration 
### Nginx

```
server {
    listen 80;
    server_name cloud.cdfr.net;
    return 301 https://$server_name$request_uri;  # enforce https


server {
    listen 443 ssl;
    server_name cloud.cdfr.net;

    ssl_certificate /etc/ssl/_customs/cdfr.net.crt;
    ssl_certificate_key /etc/ssl/_customs/cdfr.net.key;

    # Path to the root of your installation
    root /var/www/cloud.cdfr.net/owncloud;
    index index.php;

    client_max_body_size 10G; # set max upload size
    fastcgi_buffers 64 4K;

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    ##
    # Roundcube
    ##
    location ~ ^/roundcube(/.+?\.php) {
        root /var/www/cloud.cdfr.net;
        fastcgi_index index.php;
        fastcgi_param PATH_INFO $1;
        include fastcgi_params;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
    }
    location ~ ^/roundcube {
        root /var/www/cloud.cdfr.net;
    }

    ##
    # Owncloud
    ##
    rewrite ^/caldav(.*)$ /remote.php/caldav$1 redirect;
    rewrite ^/carddav(.*)$ /remote.php/carddav$1 redirect;
    rewrite ^/webdav(.*)$ /remote.php/webdav$1 redirect;
    error_page 403 = /core/templates/403.php;
    error_page 404 = /core/templates/404.php;

    location ~ ^/(data|config|\.ht|db_structure\.xml|README) {
        deny all;
    }

    location / {
        rewrite ^/.well-known/host-meta /public.php?service=host-meta last;
        rewrite ^/.well-known/host-meta.json /public.php?service=host-meta-json last;
        rewrite ^/.well-known/carddav /remote.php/carddav/ redirect;
        rewrite ^/.well-known/caldav /remote.php/caldav/ redirect;
        rewrite ^(/core/doc/[^\/]+/)$ $1/index.html;
        try_files $uri $uri/ index.php;
    }

    location ~ ^(.+?\.php)(/.*)?$ {
        try_files $1 =404;
        include fastcgi_params;
        fastcgi_param PATH_INFO $2;
        fastcgi_param HTTPS on;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
    }

    location ~* ^.+\.(jpg|jpeg|gif|bmp|ico|png|css|js|swf)$ {
        expires 30d;
        access_log off;
    }
}
```

## Manual Database Configuration

### MySQL
```
CREATE TABLE IF NOT EXISTS `*OC_DB_PREFIX*roundcube` (
  `id` Bigint(20) NOT NULL AUTO_INCREMENT,
  `oc_user` varchar(4096) NOT NULL DEFAULT ' ',
  `mail_user` varchar(4096) NOT NULL DEFAULT ' ',
  `mail_password` varchar(4096) NOT NULL DEFAULT ' ',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=4 ;
```
### Postgres
```
CREATE TABLE IF NOT EXISTS "*OC_DB_PREFIX*roundcube" ( 
  "id" Integer PRIMARY KEY, 
  "oc_user" varchar(4096) NOT NULL DEFAULT ' ',
  "mail_user" varchar(4096) NOT NULL DEFAULT ' ', 
  "mail_password" varchar(4096) NOT NULL DEFAULT ' ' 
 ); 
```

### SQLite
```
CREATE TABLE IF NOT EXISTS `*OC_DB_PREFIX*roundcube` (
	`id` INTEGER PRIMARY KEY AUTOINCREMENT,
	`oc_user` varchar (4096) NOT NULL DEFAULT '',
	`mail_user` varchar (4096) NOT NULL DEFAULT '', 
	`mail_password` varchar (4096) NOT NULL DEFAULT''
);
```


## RevealJS


## StorageCharts2