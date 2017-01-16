This page describes how to work with the source code and how to build the 
application for yourself.


Requirements
============

The only requirement in order to run and build the application from source code 
is Tcl.


Windows
-------

To make the build process on Windows as easy as possible, we're shipping Tcl
in the repository within `utils/tclkitsh-win32.upx.exe`. The file was taken from
[equi4.com](http://equi4.com/tclkit/download.html). This means there are no 
further steps required.


Mac OS X
--------

Tcl is provided by Mac OS X by default. There are no further steps required.


Linux
-----

Tcl is available for mostly all linux distributions. If it is not installed yet,
install the corresponding package - e.g. for Debian / Ubuntu:

```bash
sudo apt-get install tcl
```


Development Scripts
===================

The root folder of the repository contains scripts for some development tasks.

-   `start.tcl` / `start.bat` starts the application from source code. Use these 
    scripts to test your modifications to the source code.

-  `build.tcl` / `build.bat` creates executable binaries for the end user / 
    customer. The created executable files are stored in the newly created 
    `target` folder.

-  `clean.tcl` / `clean.bat` removes files, that were created with previous 
    builds.

On Windows systems you may start the `*.bat` scripts simply by double clicking 
or through the command line.

On Linux and Mac OS X systems you may start the `*.tcl` scripts through the 
terminal / console.
