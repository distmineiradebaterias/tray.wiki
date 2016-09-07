### Compatibility
* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Objective
Perform a silent, unattended or slipstream installation of QZ Tray, such as in a corporate environment.

### Steps

#### Windows

We use [NSIS](http://nsis.sourceforge.net/Docs/Chapter3.html) (Nullsoft Scriptable Installer System) for Windows.

 * Install silently to the default location (run Command Prompt as Administrator)
   ```bat
   start /wait "" qz-tray-2.x.x.exe /S
   ```

 * Install silently to a non-standard location (run Command Prompt as Administrator)
   ```bat
   start /wait "" qz-tray-2.x.x.exe /S /D=C:\Program Files\QZ Tray
   ```

#### Linux

We use [Makeself](http://stephanepeter.com/makeself/) for Linux.
 * Install silently to the default location

   ```bash
   sudo qz-tray-2.x.x.run -- -y
   ```

#### Mac

We can use the `installer` command on Mac to silently install QZ Tray via the command line.  Type [(or click here): `man installer`](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man8/installer.8.html) on the command line for more examples.

* Install silently to the default location
  ```bash
  sudo installer -pkg qz-tray-2.x.x.pkg -target /
  ```

* Install silently to a non-standard location
  > **Note:**  Use at your own risk; Non-standard install locations are currently not supported.

  ```bash
  sudo installer -pkg qz-tray-2.x.x.pkg -target /Alternate/Volume
  ```

