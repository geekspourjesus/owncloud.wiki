Currently the apps in this repo only have english, german and french localization

If you want to colaborate in translations there's two ways: sent throught a pull request.

See [OwnCloud Documentation](https://doc.owncloud.org/server/8.0/developer_manual/app/l10n.html) for more techical details.

The i18n and internationalization support are a WIP see https://github.com/hypery2k/owncloud/issues/311

## Adding new locale support

Open the pot file in the app `l10n` folder, e.g. `/roundcube/src/main/php/l10n/templates/roundcube.pot`
Open this file with a translate app, like  [Poedit](http://poedit.net), translate the keys and save it to a locale folder, e.g /roundcube/src/main/php/l10n/es/roundcube

Go to the app `l10n` folder:
```
owncloud/roundcube/src/main/php/l10n: ../../../../../scripts/l10n.pl roundcube write
```

Then commit your changes

## Adding new Strings

Go to the app `l10n` folder:
```
owncloud/roundcube/src/main/php/l10n: ../../../../../scripts/l10n.pl roundcube read
```

## Requeriments

1) U must have perl environment instaled in your system.
2) U must have PO module in the perl installation. (in debian by ex. run "apt-get install liblocale-po-perl"
