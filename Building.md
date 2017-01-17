This page describes how to work with the source code and how to build the 
application for yourself.


Requirements
============

The only requirement in order to run and build the application from source code 
is [Tcl](http://tcl.tk/).


Windows
-------

To make the build process on Windows as easy as possible, we're shipping Tcl
in the repository within `utils/tclkitsh-win32.upx.exe`. The file was taken from
[equi4.com](http://equi4.com/tclkit/download.html). This means there are no 
further steps required.


Mac OS X
--------

Tcl is provided in Mac OS X by default. There are no further steps required.

[Wine](https://www.winehq.org/) is an **optional** requirement for builds on 
Mac OS X. This application is required in order to start 
`utils/ResourceHacker.exe` during the build process. 

> **Notice**
>
> If Wine is not present on your system, there are still Windows executables 
> created. But the created Windows executables don't contain the correct 
> application icon and version info. Of course you can also post process the 
> created Windows executables manually afterwards.


Linux
-----

Tcl is available for mostly all linux distributions. If Tcl is not installed 
yet, install the corresponding package - e.g. for Debian / Ubuntu:

```bash
sudo apt-get install tcl
```

[Wine](https://www.winehq.org/) is an **optional** requirement for builds on 
Linux. This application is required in order to start `utils/ResourceHacker.exe` 
during the build process. If Wine is not installed yet, install the 
corresponding package - e.g. for Debian / Ubuntu:

```bash
sudo apt-get install wine
```

> **Notice**
>
> If Wine is not present on your system, there are still Windows executables 
> created. But the created Windows executables don't contain the correct 
> application icon and version info. Of course you can also post process the 
> created Windows executables manually afterwards.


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
