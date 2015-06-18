This page describes how to work with the source code of *Remote Support Tool* and how to build the application for yourself.


Runtime Environment
===================

In order to work with the source code of *Remote Support Tool*, you will have to setup a runtime environment. The required steps depend on your operating system.


Setup a runtime environment for Windows
---------------------------------------

The runtime environment allows you to start the application (and test your changes to the source code) with the provided `start.bat` file. Beforehand you will have to install some components:

-  Download and install the latest Windows package for **Python 2.7** from [python.org](https://www.python.org/downloads/windows/). It is assumed, that Python is installed at `C:\Python27`.

-  Download and install the **Python extensions for Windows** from [sourceforge.net](http://sourceforge.net/projects/pywin32/). Please take care, that you download the correct package for Python 2.7 and your system architecture (32bit / 64bit).

-  In order to compile some of the required Python modules, you need to install a **Visual C++ Compiler**. If you don't have Visual Studio installed, you can use the free Microsoft Visual C++ Compiler for Python 2.7 from [microsoft.com](http://aka.ms/vcpython27).

- Open the command line (`cmd.exe`) and execute the following commands to install the required Python modules:
  ```
cd C:\Python27\Scripts
pip.exe install paramiko pillow psutil==2.2.1
  ```


Build Environment
=================

In order to build executable binaries for *Remote Support Tool*, you will have to setup a runtime environment and install PyInstaller in additio. The required steps depend on your operating system.


Setup a build environment for Windows
-------------------------------------

The build environment allows you to build executable binaries with the provided `build.bat` file. After the runtime environment was installed open the command line (`cmd.exe`) and execute the following commands in order to install PyInstaller.

```
cd C:\Python27\Scripts
pip.exe install pyinstaller
```