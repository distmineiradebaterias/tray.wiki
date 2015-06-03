#Raw Printing

The following code can be used for raw printing only.  If you are unsure what raw printing is, please refer to [What is Raw Printing?](https://github.com/qzind/qz-print/wiki/What-is-Raw-Printing%3F)

* [Sending Raw Commands (Java / php)](#sending-raw-commands-to-the-printer-in-javascript-and-php-raw-printing)
* [Base64 Printing](base64-printing)
* [Epson/Citizen ESC/P Printing](#epsoncitizen-escp-printing)
* [Advanced Print Spooling](#advanced-print-spooling)
* [Print Special Characters](#printing-special-characters)
* [File Printing](#file-printing)
* [XML Printing](#xml-printing)

### Sending Raw Commands to the Printer in JavaScript and php (Raw Printing)

1. **JavaScript**

   1. Insert (or modify) this JavaScript code to send commands to the printer.  This button has already been provided in `sample.html`
      ```js
      function print() {
        // Send characters/raw commands to applet using "append"
        // Hint:  Carriage Return = \r, New Line = \n, Escape Double Quotes= \"
        qz.append("A37,503,0,1,2,3,N,QZ-PRINT TEST PRINT\n");

        // Send characters/raw commands to printer
        qz.print();
       }
      ```
  _See also sample.html section_ `print()`.

    > **Note:** The raw commands provided in the sample are not intended for use with your printer, they're provided as an example.

   1. Add HTML code for a **Print** button.  This button has already been provided in `sample.html`.
      ```html
        <input type=button onClick="print()" value="Print"><br><br>
      ```
   1. Test `print.html`
      * Load page in web browser and click **"Find Printer"** button.
      * Click **"Print"** button.

1. **php Printing**

  1. If you would rather use php, replace print() function with this code:
  
   ```php
            function print() {
         // Uses the php `"echo"` function in conjunction with qz-print `"append"` function
         // This assumes you have already assigned a value to `"$commands"` with php
         qz.append(<?php echo $commands; ?>);

         // Send characters/raw commands to printer
         qz.print();
      }
   ```

***

###Base64 printing

With this function, you can send base64 encoded characters/raw commands to qz using "append64".  This will automatically convert provided base64 encoded text into text/ascii/bytes, etc.

   ```js
       function print() {
       qz.append64("SEVMTE8hICBZT1UgQVJFIFJFQURJTkcgQSBERUNPREVE");
       qz.append64("IEJBU0U2NCBNRVNTQUdFIFNFTlQgRlJPTSBKWkVCUkEu");

       // Send characters/raw commands to printer
       qz.print();
      }
   ```

***

###Epson/Citizen ESC/P Printing

1. Optional CHR() function for easier reading.

  ```js
    function chr(i) {
           return String.fromCharCode(i);
    }
  ```

1. Open cash drawer (usually connected to printer via cable).

  ```js
    function openCashDrawer() {
           qz.append(chr(27) + "\x70" + "\x30" + chr(25) + chr(25) + "\r");
           qz.print();
     }
  ```

1. Cut paper.

  ```js
   function cutPaper() {
          qz.append(chr(27) + chr(105));       // cut paper
   }
  ```

1. Basic font styling.

 ```js
    function boldAndCenter() {
         qz.append(chr(27) + chr(69) + "\r");  // bold on
         qz.append(chr(27) + "\x61" + "\x31"); // center justify
     }
 ```

***

###Advanced Print Spooling

Since version 1.0.6, qz-print has the ability to control spooling to the printer. This feature allows to print in batches of 5, 10, etc. This has advantages due to buffer limitation on certain printer models where submitting 100+ labels randomly stop in the middle of printing. In addition, some programmers have had success with using it for easier reprints.

   ```js
    function print() {

       // Mark the end of a label, in this case  P1 plus a newline character
       // qz-printknows to look for this and treat this as the end of a "page"
       // for better control of larger spooled jobs (i.e. 50+ labels)
       qz.setEndOfDocument("P1\n");
           
       // The amount of labels to spool to the printer at a time. When
       // qz-print counts this many `EndOfDocument`'s, a new print job will 
       // automatically be spooled to the printer and counting will start
       // over.
       qz.setDocumentsPerSpool("10");      

       // Send characters/raw commands to printer
       qz.print();
    }
   ```

***

###Printing Special Characters

If special ascii, chr, hex or escape characters need to be printed, use the char code, or the "\x" notation. Note, the "NUL" character, or "\x00" is not supported in JavaScript, so appendHex() is needed.

 ```js
  function print() {
     // Appends CHR(27) + CHR(29) using `"fromCharCode"` function
     qz.append(String.fromCharCode(27) + String.fromCharCode(29));

     // Appends hexadecimal data
     qz.appendHex("x00x01x02xFF");

     // Send characters/raw commands to printer
     qz.print();
      }
 ```

***

 ```js
   // Force special DOS/Win characters on UNIX/Linux
   qz.setEncoding("cp866");       // or
   qz.setEncoding("cp1252");

   // Force UTF8 characters on Windows

   qz.setEncoding("UTF-8");

   // Force MS/DOS Western Europe  (i.e. "Maçã")
   qz.setEncoding("850");

 ```

***

```js
 // Submitted via Simon on mailing list jzebra-users@googlegroups.com
 // Print GBP '£' sign using ESC/P
 // First change code page to UK
 qz.appendHex("x1Bx52x03");
 // Then just use '#' where you want your E
 qz.append("#5.00");
```

***

###File Printing

This feature allows a raw file to be spooled directly to the printer.

```js
 function printFile() {
         if (qz != null) {
            // Using qz-print's "appendFile()" function, a file containg your raw EPL/ZPL
            // can be sent directly to the printer
            // Example: 
            //     qz.appendFile("http://yoursite/zpllabel.txt"); // ...etc
            qz.appendFile(window.location.href + "/../zpl.txt");
            qz.print();
         }
   }
```

***

###XML Printing

Since version 1.0.8, qz-print has the ability to read the contents of an XML file containing Base64 encoded commands and send these commands to the printer. The function requires two parameters, the URL of the XML file and the tagname containing the Base64 encoded text.

```js
   function printXML() {
      // Appends the contents of an XML file from a SOAP response, etc.
      // a valid relative URL or a valid complete URL is required for the XML
      // file.  The second parameter must be a valid XML tag/node containing
      // base64 encoded data, i.e. <node_1>aGVsbG8gd29ybGQ=</node_1>
      // Example:
      //     qz.appendXML("http://yoursite.com/zpl.xml", "node_1");
      qz.appendXML("C:\\zpl.xml", "v7:Image");

      // Send characters/raw commands to printer
      qz.print();
   }
```
