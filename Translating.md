To make new translation, or update/correct one, you will need ``Qt Linguist`` and ``lupdate`` tools.


##On *nix
###If you're just updating:
run
``lupdate -pro qtox.pro translations/$LANGUAGE.ts`` ## don't forget to substitute ``$LANGUAGE``.

Open updated .ts file in Linguist, translate it, save, commit changes and send pull request.



###If you're adding new translation(s):
Files to edit:
```
translations/i18n.pri
res.qrc
```
In both of those files search for ``translations`` and add your language. Then proceed with steps for updating translation.

