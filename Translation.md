This page describes how internationalization is realized and how to localize the 
application for yourself.


Requirements
============

In order to extract and compile custom translations you need to install 
[GNU gettext](https://www.gnu.org/software/gettext/) on your system.


Windows
-------

For Windows systems you can download the required binaries from the 
[GnuWin32 project](http://gnuwin32.sourceforge.net/packages/gettext.htm). 

After GNU gettext was installed, you need to add the `bin` folder (containing 
the GNU gettext binaries) to your `PATH` environment variable.

Alternatively you can edit `init.tcl` and enter the full path of the *gettext*
applications - e.g.:

```batch
set XGETTEXT "C:/Program Files (x86)/GnuWin32/bin/xgettext.exe"
set MSGFMT "C:/Program Files (x86)/GnuWin32/bin/msgfmt.exe"
set MSGMERGE "C:/Program Files (x86)/GnuWin32/bin/msgmerge.exe"
```

> **TODO**:
>
> Needs further testing.


Mac OS X
--------

> **TODO**:
>
> Add documentation. Needs further testing.


Linux
-----

GNU gettext is available for mostly all linux distributions. If it is not 
installed yet, install the corresponding package - e.g. for Debian / Ubuntu:

```bash
sudo apt-get install gettext
```


Create new translations
=======================

-   Download and install a translation software, that supports 
    [GNU gettext](https://www.gnu.org/software/gettext/) (`*.po`/`*.pot` files) 
    like [Poedit](http://poedit.net/).

-   Open the translation catalog at `misc/i18n/app-support.pot` into the 
    translation software and enter your translations.

-   Save the translations into `misc/i18n/app-support/$LANGUAGE.po` (with the 
    ISO code of your translated language for `$LANGUAGE`, e.g. `en`, `es`, `fr`).

-   Execute the `i18n-compile.tcl` / `i18n-compile.bat` in order to compile
    the translation files.


Edit existing translations
==========================

-   Download and install a translation software, that supports 
    [GNU gettext](https://www.gnu.org/software/gettext/) (`*.po`/`*.pot` files) 
    like [Poedit](http://poedit.net/).

-   Open the translation file `misc/i18n/app-support/$LANGUAGE.po` (with the ISO 
    code of your translated language for `$LANGUAGE`, e.g. `en`, `es`, `fr`) 
    into the translation software and enter your modifications.

-   Save the modified translation file.

-   Execute the `i18n-compile.tcl` / `i18n-compile.bat` in order to compile
    the translation files.


Translation scripts
===================

The repository contains the following scripts, that may be helpful when you make 
changes to the translation strings in source code:

-   `i18n-extract.tcl` / `i18n-extract.bat` extracts all translatable string 
    from  the source code into the translation template at 
    `misc/i18n/app-support.pot`.

-   `i18n-merge.tcl` / `i18n-merge.bat` merges changed translatable string from 
    the source code into the translation files at `misc/i18n/app-support/*.po`.

-   `i18n-compile.tcl` / `i18n-compile.bat` compiles translations files at 
    `src/lib/app-support/msgs/*.msg` from `misc/i18n/app-support/*.po`
