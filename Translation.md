This page describes how internationalization is realized and how to localize the application for yourself.


Create new translations
=======================

-  Download and install a translation software, that supports [GNU gettext](https://www.gnu.org/software/gettext/) (`*.po` / `*.pot` files) - e.g. [Poedit](http://poedit.net/).

-  Open the translation catalog at `misc/Remote-Support-Tool.pot` into the translation software and enter your translations.

-  Save the translations into `src/locales/$LANGUAGE/LC_MESSAGES/Remote-Support-Tool.po` (with the ISO code of your translated language for `$LANGUAGE` - e.g. `en`, `es`, `fr`).

-  Also save the compiled translation file at `src/locales/$LANGUAGE/LC_MESSAGES/Remote-Support-Tool.mo`.


Edit existing translations
==========================

-  Download and install a translation software, that supports [GNU gettext](https://www.gnu.org/software/gettext/) (`*.po` / `*.pot` files) - e.g. [Poedit](http://poedit.net/).

-  Open the translation file `src/locales/$LANGUAGE/LC_MESSAGES/Remote-Support-Tool.po` (with the ISO code of your translated language for `$LANGUAGE` - e.g. `en`, `es`, `fr`) into the translation software and enter your modifications.

-  Save the modified translation file into `src/locales/$LANGUAGE/LC_MESSAGES/Remote-Support-Tool.po` and also update the compiled translation file at `src/locales/$LANGUAGE/LC_MESSAGES/Remote-Support-Tool.mo`.


Translation scripts
===================

Internationalization is realized with Python's [gettext module](https://docs.python.org/2/library/gettext.html). The repository contains the following scripts, that may be helpful when you make changes to the translation strings in source code:

-  `i18n-extract.sh` extracts all translatable string from the source code into a translation template at `misc/Remote-Support-Tool.pot`

-  `i18n-merge.sh` merges changed translatable string from the source code into the translation files at `src/locales/*/LC_MESSAGES/*.po`

-  `i18n-compile.sh` creates binary translations files at `src/locales/*/LC_MESSAGES/*.mo` from `src/locales/*/LC_MESSAGES/*.po`

You need to install [GNU gettext](https://www.gnu.org/software/gettext/) on your system in order to use these scripts - e.g. in Debian via

```
sudo apt-get install gettext
```

> **Notice:**
>
> The `i18n-*` scripts are only tested on Linux systems so far. But it should also work on OS X as long as GNU gettext is correctly installed. There are currently no equivalent batch scripts for Windows available.