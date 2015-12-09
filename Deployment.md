#Objective
Perform a silent, unattended or slipstream installation of QZ Tray, such as in a corporate environment.

#Steps

##Windows

We use [NSIS](http://nsis.sourceforge.net/Docs/Chapter3.html) (Nullsoft Scriptable Installer System) for Windows.

 * Silent install:
   ```cmd
   qz-tray-1.9.4.exe /S
   ```

 * Install silently to a non-standard location
   ```cmd
   qz-tray-1.9.4.exe /S /D="C:\Program Files\QZ Tray"
   ```

##Linux


##Mac

We can use the `installer` command on Mac to silently install QZ Tray via the command line.  `man installer` for more examples.

* Install to default location
  ```bash
  sudo installer -pkg /qz-tray-1.9.4.pkh -target /
  ```

* Install to a non-standard location
  ```bash
  sudo installer -pkg /qz-tray-1.9.4.pkh -target /foo/bar
  ```

