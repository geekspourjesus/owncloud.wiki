## RoundCube
1. enable roundcube plugin
2. type your roundcubedir in the administrator-settings (e.g. /mail, relative to the owncloud installation)
![Configuring the roundcube installation path](https://github.com/hypery2k/owncloud/raw/master/images/roundcube_adminSettings.png)

3. optional type encryptionstrings (your mailuser and password will be crypted)
4. type your mail-username and mail-password in your personal settings
![Configuring your email account settings](https://github.com/hypery2k/owncloud/raw/master/images/roundcube_userSettings.png)

5. Aktivate your autologonplugin in Roundcube (you can find it in the zip file (rouncubeplugin)
6. link your roundcube installation relative to owncloud (e.g. ``ln -s /var/www/roundcube /var/www/owncloud/mail``)
7. Enjoy it or send me your bug to https://github.com/hypery2k/owncloud