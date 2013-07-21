## RoundCube
1. Enable RoundCube Mail App: Apps > RoundCube Mail [3rd party] > Enable
2. type your roundcubedir in the administrator-settings (e.g. /mail, relative to the webserver root directory)
![Configuring the roundcube installation path](https://github.com/hypery2k/owncloud/raw/master/images/roundcube_adminSettings.png)

3. optional type encryptionstrings (your mailuser and password will be crypted)
4. type your mail-username and mail-password in your personal settings
![Configuring your email account settings](https://github.com/hypery2k/owncloud/raw/master/images/roundcube_userSettings.png)
The server-www folder structure should be /var/www/owncloud/ (Owncloud-Installation) and /var/www/mail/ (Roundcube Installation). So then you enter /mail/ in the app  preferences

5. If your using roundcube on another server you must the feature must redirect it via a proxy redirect, see http://stuf.ro/internal-redirect-to-external-url-in-apache/ You need to setup a proxy for this, because due to security reasons, see http://javascript.about.com/od/reference/a/frame3.htm 
http://blog.chromium.org/2008/12/security-in-depth-local-web-pages.html 
https://groups.google.com/forum/#!msg/google-web-toolkit/MbVNus3h5QY/ftTgPdfM7r0J
See [issue #33](https://github.com/hypery2k/owncloud/issues/33) for more details
6. Ensure, that you set $rcmail_config['ip_check'] = false; in roundcube
7. Enjoy it or send me your bug to https://github.com/hypery2k/owncloud

## Manual Database Configuration

### MySQL
``
CREATE TABLE IF NOT EXISTS `oc_roundcube` (
  `id` Bigint(20) NOT NULL AUTO_INCREMENT,
  `oc_user` varchar(4096) NOT NULL DEFAULT ' ',
  `mail_user` varchar(4096) NOT NULL DEFAULT ' ',
  `mail_password` varchar(4096) NOT NULL DEFAULT ' ',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=4 ;
``
### Postgres
TODO
### SQLite
``
CREATE TABLE IF NOT EXISTS `oc_roundcube` (
  `id` INTEGER NOT NULL AUTO_INCREMENT,
  `oc_user` varchar(4096) NOT NULL DEFAULT ' ',
  `mail_user` varchar(4096) NOT NULL DEFAULT ' ',
  `mail_password` varchar(4096) NOT NULL DEFAULT ' ',
  PRIMARY KEY (`id`)
);
``
