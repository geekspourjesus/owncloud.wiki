## RoundCube
For Updating the appliation remove it from the apps-folder in owncloud and execute the following sql commands:

1. ``DELETE FROM owncloud.oc_appconfig WHERE appid="roundcube";``
2. ``DELETE FROM owncloud.oc_preferences WHERE appid="roundcube";``
3. ``DROP TABLE owncloud.oc_roundcube;``
After that you can simply reinstall the app.