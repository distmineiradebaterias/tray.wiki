### Compatibility

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :no_entry: 1.9 | [...](Roadmap)

Video tutorials:

* [Getting Started Video](https://www.youtube.com/watch?v=wKIY4gqkIFE)

### Background

 * What is QZ Tray?  It's a cross-browser, cross-platform plugin for printing (and talking to serial/usb devices).  Here's [what it looks like](Using-QZ-Tray).
 * QZ Tray ships with a `sample.html` page to demonstrate its features.
 * The `sample.html` is bundled with the desktop software located at
  * **QZ Tray, Advanced, Open File Location, demo**
 * Need to test HTTPS support?  We have a copy of our latest `sample.html` located at https://demo.qz.io.  Warning, this is not backwards compatible with 1.9.
 * This guide assumes you have a physical or virtual printer attached.
  * For raw printing, make sure to follow the [Linux](setting-up-a-raw-printer-in-ubuntu-linux), [Windows](setting-up-a-raw-printer-in-windows) or [Mac](setting-up-a-raw-printer-in-osx) raw printer setup guide, respectively.

## Summary

In this tutorial, we will break down the API into a simplistic, bare-bones example to illustrate what is needed to print from a webpage with QZ Tray.

## The Code

1. In the `demo` folder of QZ Tray (`QZ Tray/demo/js`) there are several JavaScript files.  Three of these are essential for QZ Tray 2.0.


   | File                                | Description                 | Required |
   |-------------------------------------|-----------------------------|----------|
   | `js/qz-tray.js`                     | QZ Tray websocket wrapper | :white_check_mark: Yes |
   
   > **Note:** Optionally, you may [`npm install qz-tray sha ws`](https://www.npmjs.com/package/qz-tray)
   ```html
     <script type="text/javascript" src="js/qz-tray.js"></script>
   ```

<details>
<summary>Click to expand additional 2.0 dependencies</summary>

| File                                | Description                 | Required |
   |-------------------------------------|-----------------------------|----------|
   | `js/dependencies/rsvp-3.1.0.min.js` | ECMAScript 6 Promise lib | :white_check_mark: Yes, unless [overriden](2.0-api-overrides). |
   | `js/dependencies/sha-256.min.js` | SHA-256 hashing lib | :white_check_mark: Yes, unless [overriden](2.0-api-overrides#override-sha256). |
   | `js/qz-tray.js`                     | QZ Tray websocket wrapper | :white_check_mark: Yes |
   
   > **Note:** Optionally, you may [`npm install qz-tray sha ws`](https://www.npmjs.com/package/qz-tray) and optionally `q`|`bluebird`|`rsvp`.
   ```js
     <head>
     <meta charset="UTF-8">
     <script type="text/javascript" src="js/dependencies/rsvp-3.1.0.min.js"></script>
     <script type="text/javascript" src="js/dependencies/sha-256.min.js"></script>
     <script type="text/javascript" src="js/qz-tray.js"></script>
     </head>
   ```

</details>

1. This next portion of the code deploys QZ Tray by calling [`qz.websocket.connect()`](https://qz.io/api/qz.websocket#.connect) to bind to a local websocket instance of the running software.

   #### Connect

   ```js
   qz.websocket.connect().then(function() {
      alert("Connected!");
   });
   ```
   :bulb: **Note:** To keep trying the connection after failure:
     * [`qz.websocket.connect({ retries: 5, delay: 1}).then(...);`](https://qz.io/api/qz.websocket#.connect).
     * Need to launch QZ from the click of a button?  You can [do that too](https://gist.github.com/tresf/42a8f25124840a6c496b).
1. This next code snippet calls [`qz.printer.find(..)`](https://qz.io/api/qz.printers#.find) to find a printer name containing the word "zebra" (e.g. `Zebra LP2844`, etc) . This can only be called after a successful connection.

   #### Find Printer

   ```js
   qz.printers.find("zebra").then(function(found) {
      alert("Printer: " + found);
   });
   ```

   * You can also list all of the printers attached to the system:

   ```js
    function findPrinters() {
      qz.printers.find().then(function(data) {
         var list = '';
         for(var i = 0; i < data.length; i++) {
            list += "&nbsp; " + data[i] + "<br/>";
        }
        displayMessage("<strong>Available printers:</strong><br/>" + list);
     }).catch(function(e) { console.error(e); });
   }
   ```

   ⚠️ **Warning:** Mac users: Due to discrepancies in printer search behavior, the printer may be listed differently to Java versus the System Preferences.  e.g. `Zebra LP2844` may list in Java as `Zebra_LP2844`.  See [`qz-print/131`](https://github.com/qzind/qz-print/issues/131#issuecomment-170973569) for more information.

1. Finally, we send the printer some data using [`qz.print(...)`](https://qz.io/api/qz#.print).  This can only be called after a successful connection.

   #### Send Data

   ```js
   var config = qz.configs.create("Zebra LP2844-Z");               // Exact printer name from OS
   var data = ['^XA^FO50,50^ADN,36,20^FDRAW ZPL EXAMPLE^FS^XZ'];   // Raw commands (ZPL provided)

   qz.print(config, data).then(function() {
      alert("Sent data to printer");
   });
   ```

1. That's it! Now chain them all together.

   #### Chaining Requests

   ```js
   qz.websocket.connect().then(function() { 
      return qz.printers.find("zebra");              // Pass the printer name into the next Promise
   }).then(function(printer) {
      var config = qz.configs.create(printer);       // Create a default config for the found printer
      var data = ['^XA^FO50,50^ADN,36,20^FDRAW ZPL EXAMPLE^FS^XZ'];   // Raw ZPL
      return qz.print(config, data);
   }).catch(function(e) { console.error(e); });
   ```

## Migration Guide

##### Function matrix

| 1.9                         | 2.0                            |
| ----------------------------|--------------------------------|
| Callback driven, synchronous | [Promise](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise) driven, asynchronous |
| `deployQZ()`                | [`qz.websocket.connect()`](#connect)       |
| `qz.findPrinter(...)`       | [`qz.printers.find(..)`](#find-printer)              |
| `qz.append(...)`            | No direct equivalent.  See [Raw Printing](2.0-Raw-Printing#generic) example.               |
| `qz.appendImage(...)`       | No direct equivalent.  See [Image Printing](2.0-Pixel-Printing#image-printing) example.               |
| `qz.appendHTML(...)`        | No direct equivalent.  See [HTML Printing](2.0-Pixel-Printing#html-printing) example.               |
| `qz.print()`                | [`qz.print(config, data)`](2.0-Raw-Printing#generic)                   |
| `qz.printPS()`              | [`qz.print(config, data)`](2.0-Pixel-Printing)                   |
| `qz.printHTML()`            | [`qz.print(config, data)`](2.0-Pixel-Printing#html-printing)                   |
| `qz.setPaperSize(...)`      | [`qz.configs.create(..., { units: 'in', size: { width: 8.5, height: 11 } });`](2.0-pixel-printing#page-size)|
| `qz.setAutoSize(...)`       | [`qz.configs.create(..., { scaleContent: ... });`](2.0-pixel-printing#disable-autoscale) |
| `qz.setOrientation(...)`    | [`qz.configs.create(..., { orientation: ... });`](2.0-pixel-printing) |
| `qz.setEncoding(...)`       | `qz.configs.create("...", { encoding: 'UTF-8' /* etc */ });` |
| `qz.findPorts()`            | [`qz.serial.findPorts()`](2.0-Serial-Communication#list-serial-ports)
| `qz.openPort(...)`          | [`qz.serial.openPort(...)`](2.0-Serial-Communication#open-and-close-ports)
| `qz.closePort(...)`         | [`qz.serial.closePort(...)`](2.0-Serial-Communication#open-and-close-ports)
| `qzReady()`                 | `qz.websocket.connect()`[**`.then(function() { ... })`**](#chaining-requests) |
| `qzDoneFinding()`           | `qz.printers.find(...)`[**`.then(function() { ... })`**](#chaining-requests) |
| `qzDoneAppending()`         | No direct equivalent, resolves promise [at print time](2.0-Pixel-Printing#image-printing). |
| `qzDoneFindingPorts()`      | `qz.serial.findPorts()`[**`.then(function() { ... })`**](2.0-Serial-Communication#list-serial-ports) | 
| `qzDoneOpeningPort()`       | `qz.serial.openPort(..., ...)`[**`.then(function() { ... })`**](2.0-Serial-Communication#open-and-close-ports) |


## What Next?

 * Looking for another language?  See our [Raw Printing](2.0-raw-printing) tutorial for [ZPL](2.0-raw-printing#zpl), [EPL](2.0-raw-printing#epl), [ESC/P](2.0-raw-printing#escp) or try our [Generic](2.0-raw-printing#generic) method.
 * QZ Tray can do much more than print [raw commands](2.0-Raw-Printing). It can print:
  * [PDFs](2.0-Pixel-Printing#pdf-printing), [HTML](2.0-Pixel-Printing#html-printing), [Images](2.0-Pixel-Printing#image-printing)
 * It can send and receive data from:
  * [USB](2.0-USB-Communication) and [Serial](2.0-Serial-Communication) attached devices
 * It can print silently, but only if messages are [digitally signed](2.0-Signing-Messages).