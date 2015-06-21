This page contains some notes about VNC clients, that may be used by the support staff on the opposite side of *Remote Support Tool*. 

TightVNC
========

TightVNC on Windows
-------------------

-  Download *TightVNC* for Windows from [tightvnc.com](http://www.tightvnc.com/download.php) and install the *TightVNC viewer* component. 
-  Start *TightVNC viewer* and click on the `Listening mode` button (see [FAQ](http://www.tightvnc.com/winst.php#start_view) and [description](http://www.eggplant.pro/blog/remote-support-with-vnc-listening-mode/)).


TightVNC on Linux
-----------------

-  Install via:

   ```bash
   sudo apt-get install xtightvncviewer
   ```
-  Start VNC client in listening mode on port `5500` via:

   ```bash
   xtightvncviewer -listen
   ```
-  Start VNC client in listening mode on port `5500` with some compression options via:

   ```bash
   xtightvncviewer -listen -bgr233 -quality 0 -compresslevel 9 -encodings "tight copyrect raw"
   ```


RealVNC
=======

RealVNC was open source up to version 4.1. The latest open source versions are still available for download at [realvnc.com](https://www.realvnc.com/download/open/).


RealVNC on Windows
------------------

-  The open source version for Windows supports listening mode. Open the start menu after installation and select **Programs → RealVNC → VNC Viewer 4 → Run Listening VNC Viewer**. Please consult the documentations for further informations.
-  The newer / commercial versions support listening mode as described in the [user guide](https://www.realvnc.com/products/vnc/documentation/5.2/guides/user/af1050529.html).


RealVNC on Mac OS X
-------------------

-  As far as we know, Mac OS X is not supported by the open source version. 
-  The newer / commercial versions support listening mode as described in the [user guide](https://www.realvnc.com/products/vnc/documentation/5.2/guides/user/af1050529.html).


RealVNC on Linux
----------------

-  Install last open source version (4.1) via:

   ```bash
   sudo apt-get install xvnc4viewer
   ```
-  Start VNC client in listening mode on port `5500` via:

   ```bash
   xvnc4viewer -listen
   ```

TigerVNC
========

The VNC client of [TigerVNC](http://tigervnc.org/) is available for Windows, Mac OS X and Linux and also supports listening mode. But we did not test this and can't give any further advices so far.


TurboVNC
========

The VNC client of [TurboVNC](http://www.turbovnc.org/) is available for Windows, Mac OS X and Linux and also supports listening mode. But we did not test this and can't give any further advices so far.


UltraVNC
========

The VNC client of [UltraVNC](http://www.uvnc.com/) is available for Windows and also supports listening mode (according to the [documentation](http://www.uvnc.com/docs/uvnc-viewer.html)). But we did not test this and can't give any further advices so far.
