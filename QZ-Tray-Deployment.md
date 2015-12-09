How to roll out QZ Tray in a corporate environment.

##Windows

We use NSIS (Nullsoft Scriptable Installer System) for Windows

 * Silent install:
   ```cmd
   qz-tray-1.9.4.exe /S
   ```

 * Install to a non-standard location
   ```cmd
   qz-tray-1.9.4.exe /D="C:\Program Files\QZ Tray"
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

