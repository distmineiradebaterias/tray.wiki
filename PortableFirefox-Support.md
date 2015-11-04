![image](https://cloud.githubusercontent.com/assets/6345473/10951165/eedc0804-8309-11e5-88f0-ba46b346e8f7.png)

##Background
 * By default, QZ Tray will use the windows registry for locating the Firefox installation path.
 * For FirefoxPortable users this poses a problem as HTTPS support will not work due to the inability for QZ Tray to locate the Firefox installation location.
 * For HTTPS to function properly with PortableFirefox, a user must re-running the `windows-keygen.js` script and supply a 4th parameter ([QZ Tray 1.9.5 and higher](https://github.com/qzind/qz-print/commit/93838edf1009d826fb6fa8887cd8f5daf7cf8bbd)).

##Steps
 1. Start CMD as Administrator
 2. Run the following command, where `E:\FirefoxPortable` is the full path to the FirefoxPortable installation.

   ```cmd
   cscript //E:jscript "%PROGRAMFILES%\QZ Tray\auth\windows-keygen.js" "" "" "" "E:\FirefoxPortable"
   ```

 3. If the installation succeeds, HTTPS support should be installed properly for FirefoxPortable.  Test by visiting https://demo.qz.io