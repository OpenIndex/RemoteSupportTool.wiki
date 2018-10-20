This page describes how to work with the source code and how to build the application for yourself.


Requirements
============

In order to build the application for yourself you need *OpenJDK 10*, which is provided by [*AdoptOpenJDK*](https://adoptopenjdk.net/) and [*Azul Systems*](https://www.azul.com/downloads/zulu/).

Besides this it is recommended to use an IDE, that supports *Java 10*. A project for [*IntelliJ IDEA*](https://www.jetbrains.com/idea/) is provided in the project repository but an import into *Netbeans* and *Eclipse* should also be possible.

In case you don't use an IDE, you also need to install [*Apache Maven*](https://maven.apache.org/). Most IDE's already provide *Apache Maven*. Therefore a separate installation is not strictly necessary.


Windows
-------

You should be able to compile the application on *Windows* systems. But the creation of application bundles (that contain the *OpenJDK* runtime environment) most probably won't work. Currently the easiest solution to create the application bundles on *Windows* systems should be a separate *Linux* installation in a [*VirtualBox*](https://www.virtualbox.org/) or [*VMWare*](https://www.vmware.com/). Maybe creating the application bundles through [*Cygwin*](https://www.cygwin.com/) also works.


macOS
-----

You should be able to compile the application on *macOS* systems. But in order to create an application bundle (that contains the *OpenJDK* runtime environment)

-   for *Linux* systems, you'll need to install [*makeself*](https://makeself.io/) on your system.
-   for *Windows* systems, you'll need to install [*p7zip*](https://www.7-zip.org/) on your system.

If you like to sign the compiled JAR files, you also need [*GnuPG*](https://www.gnupg.org/).

The dependencies are available through [*Homebrew*](https://brew.sh/) (see formulas for [*p7zip*](https://formulae.brew.sh/formula/p7zip), [*makeself*](https://formulae.brew.sh/formula/makeself), [*gnupg*](https://formulae.brew.sh/formula/gnupg) and [*maven*](https://formulae.brew.sh/formula/maven)). They can be installed via:

```bash
brew install p7zip makeself gnupg maven
```

Linux
-----

You should be able to compile the application on *Linux* systems. But in order to create an application bundle (that contains the *OpenJDK* runtime environment) you should install the following packages from your distribution:

-   Creating application bundles for *Linux* systems requires [*makeself*](https://makeself.io/).
-   Creating application bundles for *Windows* systems requires [*p7zip*](https://www.7-zip.org/).

If you like to sign the compiled JAR files, you also need [*GnuPG*](https://www.gnupg.org/).

The dependencies should be packages by your *Linux* distribution - e.g. on *Debian* / *Ubuntu* you can install them via:

```bash
apt-get install makeself p7zip gnupg maven
```


Obtain OpenJDK for cross platform bundling
------------------------------------------

In order to create cross platform application bundles we need to obtain *OpenJDK* for each supported target platform. Unfortunately there is no easy solution available for this task yet. Therefore we've added some bash scripts in the folder [`release/share/openjdk`](https://github.com/OpenIndex/RemoteSupportTool/tree/develop/release/share/openjdk).

-   [`init-linux32.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/share/openjdk/init-linux32.sh) downloads *OpenJDK* for *Linux* i686 and creates a *OpenJDK* runtime environment in the `release/share/openjdk/runtime/linux32` folder
-   [`init-linux64.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/share/openjdk/init-linux64.sh) downloads *OpenJDK* for *Linux* x86_64 and creates a *OpenJDK* runtime environment in the `release/share/openjdk/runtime/linux64` folder
-   [`init-mac64.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/share/openjdk/init-mac64.sh) downloads *OpenJDK* for *macOS* and creates a *OpenJDK* runtime environment in the `release/share/openjdk/runtime/mac64` folder
-   [`init-windows32.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/share/openjdk/init-windows32.sh) downloads *OpenJDK* for *Windows* 32bit and creates a *OpenJDK* runtime environment in the `release/share/openjdk/runtime/windows32` folder
-   [`init-windows64.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/share/openjdk/init-windows64.sh) downloads *OpenJDK* for *Windows* 64bit and creates a *OpenJDK* runtime environment in the `release/share/openjdk/runtime/windows64` folder

These scripts only have to be executed once for each target platform. The created *OpenJDK* runtime environments in the `release/share/openjdk/runtime` folder are used for future packaging.


Development Tasks
=================


Cleanup
-------

In order to clean up the whole project folder you might start `mvn-clean.sh` or enter `mvn clean` on the command line from the root folder of the repository. IDE's like *IntelliJ IDEA*, *Netbeans* or *Eclipse* should also provide additional ways to execute this task.


Compilation
-----------

In order to compile the application you might start `mvn-install.sh` or enter `mvn clean install` on the command line root folder of the repository. IDE's like *IntelliJ IDEA*, *Netbeans* or *Eclipse* should also provide additional ways to execute this task.

Compiled JAR files and all dependencies are written into the `release/target/modules` folder.


Prepare for release
-------------------

In order to prepare the application for release you might start `mvn-release.sh` or enter `mvn -Popenindex-release clean install` on the command line from the root folder of the repository. IDE's like *IntelliJ IDEA*, *Netbeans* or *Eclipse* should also provide additional ways to execute this task.

By default *Maven* tries to sign the created JAR files. To make this work, you need to install *GnuPG*, create a keypair and register its name in *Maven*'s `settings.xml`:

```xml
  <profiles>
    <profile>
      <id>openindex-release</id>
      <properties>
        <gpg.keyname>0x12345678</gpg.keyname>
      </properties>
    </profile>
  </profiles>
```

Alternatively you can disable JAR signing by setting the property `<gpg.skip>true</gpg.skip>` in the project's [`pom.xml`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/pom.xml).


Create application bundles
--------------------------

After the release was prepared, you can create the application bundles for the different target platforms by executing these scripts in the [`release`](https://github.com/OpenIndex/RemoteSupportTool/tree/develop/release) folder:

-   [`bundle-linux.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/bundle-linux.sh) creates the application bundles for *Linux* i686 & x86_64 in the `release/target` folder
-   [`bundle-mac.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/bundle-mac.sh) creates the application bundles for *macOS* in the `release/target` folder
-   [`bundle-windows.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/bundle-windows.sh) creates the application bundles for *Windows* 32bit & 64bit in the `release/target` folder


Sign application bundle for macOS
---------------------------------

In order to make the application easily startable for your customers on *macOS*, you need to sign it with a *Developer ID* (see also [Developer ID and Gatekeeper](https://developer.apple.com/developer-id/)). You can obtain a *Developer ID* by participating on the [*Apple Developer Program*](https://developer.apple.com/programs/), which currently costs 99 USD per year for individuals.

After you've joined the *Apple Developer Program* you can register the application under a certain identifier - e.g. `com.mycompany.support.*`. Put this identifier into the application bundle:

-   Edit [`release/src/macos/Customer.app/Contents/Info.plist`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/src/macos/Customer.app/Contents/Info.plist) and enter your identifier into

    ```xml
    <key>CFBundleIdentifier</key>
    <string>com.mycompany.support.customer</string>
    ```

-   Edit [`release/src/macos/Staff.app/Contents/Info.plist`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/src/macos/Staff.app/Contents/Info.plist) and enter your identifier into

    ```xml
    <key>CFBundleIdentifier</key>
    <string>com.mycompany.support.staff</string>
    ```

You might also want change the values for `CFBundleName` and `CFBundleDisplayName` in the `Info.plist` files.

Afterwards edit [`release/codesign-mac.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/codesign-mac.sh) and place the name of your development certificate provided by *Apple* in the `KEY` variable, e.g.:

```bash
KEY="Developer ID Application: John Smith (1234567890)"
```

You can obtain the name of the certificate from the [*Keychain Access utility*](https://support.apple.com/guide/keychain-access/what-is-keychain-access-kyca1083/mac) (*Applications* -> *Utilities*).

After preparing the application for release and launching [`release/bundle-mac.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/bundle-mac.sh) you can sign the *macOS* application bundles via [`release/codesign-mac.sh`](https://github.com/OpenIndex/RemoteSupportTool/blob/develop/release/codesign-mac.sh). The signed application bundles are stored into the `release/signed` folder.

**Notice:** Signing the application for *macOS* requires a *macOS* system. As far as we know you can't do code signing from other operating systems.
