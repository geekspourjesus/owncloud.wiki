Currently the apps in this repo only have english and deusland translations made.

If u plain to colaborate in translations there's two ways: by a colaborative community applications such like transfiex etc etc or by only upload the file translated throught a pull request.

The i18n and internationalization support are a WIP see https://github.com/hypery2k/owncloud/issues/311

## Simples way: using a template file and added to the pull request

Clone the repository, search for pot template php files with empty strings and start translating, when done create a pull request.

(under construction)

## Avanced way: using the translation program interface defined by mantainer

Currently there is no consensus about which interfaces or specific utility for translating will be used for apps here.

If defined one, it's a very simple way, in the following general steps:

1) open a respective web account if a program its online web, otherwise open the program from the linux desktop
2) create a file / project regarding its translation, or if used desktop and open new from pot files template.
3) the program will offer a text file with fill empty texts and parallel texts in the original language, that will be the original language from mantainer, here its english.
4) at the end, save, and then the maintainer takes changes and will rise to the repository here.