This page describes how to work with the source code and how to build the application for yourself.


Development Scripts
===================

The root folder of the repository contains scripts for some administrative tasks.

-  `start.sh` / `start.bat` starts the application from source code. Use these scripts to test your modifications to the source code. These scripts require a correctly configured runtime environment (see below).

-  `build.sh` / `build.bat` creates executable binaries for the end user / customer. Use these scripts to build your own binaries with your customizations / modifications. The created executable files are stored in the newly created `target` folder. These scripts require a correctly configured runtime and build environment (see below).


Runtime Environment
===================

In order to work with the source code of *Remote Support Tool*, you will have to setup a runtime environment. The required steps depend on your operating system.


Setup a runtime environment for Windows
---------------------------------------

The runtime environment allows you to start the application (and test your changes to the source code) with the provided `start.bat` file. Beforehand you will have to install some components.

-  Download and install the latest Windows package for **Python 2.7** from [python.org](https://www.python.org/downloads/windows/). It is assumed, that Python is installed at `C:\Python27`.

-  Download and install the **Python extensions for Windows** from [sourceforge.net](http://sourceforge.net/projects/pywin32/). Please take care, that you download the correct package for Python 2.7 and your system architecture (32bit / 64bit).

-  In order to compile some of the required Python modules, you need to install a **Visual C++ Compiler**. If you don't have Visual Studio installed, you can use the free Microsoft Visual C++ Compiler for Python 2.7 from [microsoft.com](http://aka.ms/vcpython27).

-  Open the command line (`cmd.exe`) and execute the following commands to install the **required Python modules**:
   ```
   cd C:\Python27\Scripts
   pip.exe install paramiko pycrypto pillow psutil==2.2.1
   ```


Setup a runtime environment for Mac OS X
----------------------------------------

The runtime environment allows you to start the application (and test your changes to the source code) with the provided `start.sh` file. Beforehand you will have to install some components.

-  Download and install the **Command line tools for Xcode** for your OS X version from [developer.apple.com](http://developer.apple.com/downloads/) (free registration required).

-  Open a terminal and enter the following commands in order to install **pip**:
   ```
   curl -o get-pip.py https://bootstrap.pypa.io/get-pip.py
   sudo python get-pip.py
   ```

-  Open a terminal and enter the following commands in order to install the **required Python modules**:
   ```
   sudo pip install paramiko pycrypto numpy pillow psutil==2.2.1
   ```


Setup a runtime environment for Linux
-------------------------------------

The runtime environment allows you to start the application (and test your changes to the source code) with the provided `start.sh` file. Beforehand you will have to install some components.

-  Install **Python** and the **required modules** via
   ```
   sudo apt-get install python2.7 python-tk python-psutil python-imaging python-pil.imagetk
   ```

-  Install **Paramiko**

   1.  via package system
       ```
       sudo apt-get install python-paramiko
       ```

   2.  or via **pip**
       ```
       sudo apt-get install python-pip python2.7-dev
       sudo pip install paramiko
       ```

> **Notice:**
>
> Installing **Paramiko** via **pip** is recommended. This makes sure, that the latest version of **Paramiko** / **PyCrypto** is used.

> **Notice:**
>
> Most Linux distributions should provide prebuild packages to setup a runtime environment. In this documentation we're referring to a Debian system. Other distributions may have slightly different commands / package names.


Build Environment
=================

In order to build executable binaries for *Remote Support Tool*, you will have to setup a runtime environment and install PyInstaller in addition. The required steps depend on your operating system.


Setup a build environment for Windows
-------------------------------------

The build environment allows you to build executable binaries with the provided `build.bat` file. After the runtime environment was installed, open the command line (`cmd.exe`) and execute the following commands in order to install **PyInstaller**.

```
cd C:\Python27\Scripts
pip.exe install pyinstaller
```

> **Notice:**
>
> There are some problems with **PyInstaller** 3.2 on Windows systems. Until no newer version is available through **pip** you should use the latest development build.


Setup a build environment for Mac OS X
--------------------------------------

The build environment allows you to build executable binaries with the provided `build.sh` file. After the runtime environment was installed, open the terminal and execute the following command in order to install **PyInstaller**.

```
sudo pip install pyinstaller
```


Setup a build environment for Linux
-----------------------------------

The build environment allows you to build executable binaries with the provided `build.sh` file. After the runtime environment was installed, you need to install **PyInstaller** with one of these methods:

-  Install **PyInstaller** via **pip** with the following commands:
   ```
   sudo apt-get install python-pip python2.7-dev
   sudo pip install pyinstaller
   ```

-  Install the latest development build of **PyInstaller** with the following commands:
   ```
   sudo apt-get install git
   mkdir pyinstaller-dev
   cd pyinstaller-dev
   git clone https://github.com/pyinstaller/pyinstaller.git .
   python setup.py build
   sudo python setup.py install
   ```

> **Notice:**
>
> Make sure to use **PyInstaller** in version 3 or newer. In case of problems with the build process you can try to install the latest development build as described above.

> **Notice:**
>
> Most Linux distributions should provide prebuild packages to setup a build environment. In this documentation we're referring to a Debian system. Other distributions may have slightly different commands / package names.