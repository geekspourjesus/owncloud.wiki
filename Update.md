## Updating or removing manually and application

For Updating and appliation remove it from the apps-folder in owncloud and execute the following sql commands:

1. ``DELETE FROM owncloud.oc_appconfig WHERE appid="<nameapp>";``
2. ``DELETE FROM owncloud.oc_preferences WHERE appid="<nameapp>";``
3. ``DROP TABLE owncloud.oc_<nameapp>;``

Where the `<nameapp>` are the app name id, for example for roundcube app the nameapp are "roundcube" and for storagecharts2 are "storagecharts2".

some special applies, by example in the cae of storage charts 2 u must delete two tables event one.

For this woncloud apps wiki, each wiki page information handles its particular installation or removal procedures.