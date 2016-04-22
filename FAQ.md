### Compatibility

* :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### What is the difference between QZ Print and QZ Tray?
 * **QZ Tray** uses [websockets](http://en.wikipedia.org/wiki/WebSocket) to communicate to the browser without the use of [NPAPI](http://en.wikipedia.org/wiki/NPAPI).  On the contrary, in order for **QZ Print** (formerly "jzebra") to work, NPAPI **must** be enabled in the web browser.  This is a concern because Google (Chrome) has [disabled NPAPI in Chrome 32 and higher](https://www.chromium.org/developers/npapi-deprecation).  NPAPI was permanently blocked in Chrome in September 2015.  NPAPI will be permanently blocked in Firefox in [January 2017](https://blog.mozilla.org/futurereleases/2015/10/08/npapi-plugins-in-firefox/).

 * For API changes, see [QZ Print vs QZ Tray](1.9-qz-print-vs-qz-tray).

***

### What are the minimum system requirements?

#### Java Versions
   
| Product           | Minimum Version             |
| ------------------|-----------------------------|
| QZ Tray           | Java 7 / OpenJDK 1.7*       |
| QZ Print          | Java 6 / OpenJDK 1.6        |

\*HTML printing in QZ Tray 2.0 requires Java 8 + Java FX

#### Operating Systems

| Operating System  | Minimum Version                |
| ------------------|--------------------------------|
| Apple OS X        | OS X 10.7 Lion or higher*      |
| Microsoft Windows | Windows XP or higher*         |
| Linux             | Ubuntu 12.04 Precise or higher |

\*Safari 5.1.7 is bundled with Lion but is not supported.  Alternate browser required.<br>
\*Windows XP requires manual certificate installation. Will prompt at install time.

#### Web Browsers

| Web Browser       | Minimum Version             |
|-------------------|-----------------------------|
| Safari            | Safari 6.0.3 or higher      |
| Firefox           | Firefox 31 or higher*       |
| Chrome            | Chrome 31 or higher         |
| Internet Explorer | IE 10 or higher*            |
| Microsoft Edge    | 20.x or higher*             |
\* Firefox requires a [browser restart for HTTPS](using-qz-tray#firefox-steps)<br>
\* IE/Edge on domain networks require ["Automatically detect intranet network" unchecked](https://cloud.githubusercontent.com/assets/6345473/14730158/20bbc480-0812-11e6-93fe-81a175326ecf.png).
***

### How much does QZ Tray cost?
 * QZ Tray is free.  Organizations wishing to print silently are required to purchase a certificate from QZ Industries, LLC or implement their [own root certificate](2.0-Signing-Messages#prerequisites).  Pricing options can be found on QZ's homepage at https://qz.io.

### What does the premium version of QZ Tray offer?
 * The premium version of QZ Tray provides you the ability to generate a certificate to print silently.  Without this certificate, you will be given a warning on *each* print that an untrusted website is requesting to access local resources.  This certificate is valid for one year and must be renewed to continue silent printing.  Additionally, there are *no* client or user limitations; this certificate is valid for as many client/users as you need.

 * The purchase of the premium version also provides technical support for one year.  The Technical Support Team of QZ Industries, LLC will work diligently to help you integrate QZ Tray into your environment.  All questions are promised to be answered as fast as possible (usually well within a 24-hour period).

***

### Can a new version be installed on top of an old version?
 * Yes, installation of a new version will succeed even if an older version is present and/or running.
 * **Note:**  QZ Tray 2.0 is not backwards compatible with QZ tray 1.9.

***

### Does QZ Tray support HTTPS (SSL)?
 * Yes, QZ Tray currently supports web pages hosted with 2048-bit SSL encryption using a just-in-time certificate installation method (all OSs require the certificate to be installed and trusted locally by your PC). Questions or concerns about the certificate installation can be directed at https://qz.io/support.  For a specific list of supported browsers, see [Web Browsers](#web-browsers) above.

***

### Invalid JSON
 * If the browser console says `Invalid JSON`, try changing your HTTP headers in the sign-message example to use `text/plain` instead of `application/json`.  In PHP, this is done via:

   ```diff
   - header('Content-Type: application/json');
   + header('Content-Type: text/plain');
   ```

  **Note:** This technique will vary depending on the server-side language being used.

***

### How do I debug QZ Tray?
 * The recommended approach for getting verbose output from QZ Tray is to launch QZ Tray from command line.  This will expose the Java Console with detailed information about debug messages and exceptions including full backtrace of where a particular exception occurred.

   **Basic syntax**

   ```bash
   java -jar qz-tray.jar
   ```

   **Windows**

   ```cmd
   java -jar "%PROGRAMFILES%\QZ Tray\qz-tray.jar"
   ```

   **Mac OS X**

   ```bash
   /Applications/QZ\ Tray.app/Contents/MacOS/QZ\ Tray
   ```

   **Linux/Other**

   ```bash
   java -jar /opt/qz-tray/qz-tray.jar
   ```

***
   
### How do I debug WebSockets?

By default, QZ Tray suppresses verbose websocket information from the console, however occasionally this information may be useful for debugging/troubleshooting connectivity issues.

#### Debugging WebSockets in 2.0

   * **2.0 Only** - Using the [`qz.api.showDebug(...)`](https://qz.io/api/qz.api#.showDebug) API option, verbose connection details will logged to the browser's console.

   ```javascript
   qz.api.showDebug(true);  // must be called prior to calling qz.websocket.connect()
   ```

#### Debugging WebSockets in 1.9

   * **1.9 Only** - Using the [`deployQZ(...)`](https://github.com/qzind/qz-print/blob/1.9/js/qz-websocket.js#L50) API option, verbose connection details will logged to the browser's console.

   ```javascript
   deployQZ(null, true);  // usage: deployQZ(hostname, debug);
   ```