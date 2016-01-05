The following tutorial is for **QZ Tray 2.0 _only_**.  QZ Tray 2.0 has a completely separate API, and the following code snippets will not work with QZ Tray 1.9.  If you are using QZ Tray 1.9, please refer to [this guide](raw-printing) for raw printing.


The following code can be used for raw printing only.  If you are unsure what raw printing is, please refer to [What is Raw Printing?](what-is-raw-printing)


* [Sending Raw Commands (Java / php)](#sending-raw-commands-to-the-printer-in-javascript-and-php)
* [Base64 Printing](#base64-printing)
* [ESC/P Printing](#escp-printing)
* [Advanced Print Spooling](#advanced-print-spooling)
* [Special Characters](#special-characters)
* [File Printing](#file-printing)
* [XML Printing](#xml-printing)
* [Filesystem Printing](#filesystem-printing)

### Raw Commands

1. **JavaScript**

   * Insert (or modify) this JavaScript code to send commands to the printer.  This button has already been provided in `sample.html`
   ```js
   function print() {
        $("#rawLanguage").val("ZPLII"); //add comment what this does
        var config = getUpdatedConfig(); //add comment how this grabs config info

        var printData = [
            '^XA\n',
            '^F5\n',
            '^XZ\n'
        ];

          qz.print(config, printData).catch(displayError);
   }
   ```

    > **Note:** The raw commands provided in the sample may not work with your printer.  Please reference your printer's programming guide for more information.

   * Add HTML code for a **Print** button.  This button has already been provided in `sample.html`.
   ```html
   <input type="button" onclick="print()" value="Print"></input>
   ```
   * Test `print.html`
      * Load page in web browser and click **"Find Printer"** button.
      * Click **"Print"** button.
  
***

###ZPL printing

Similar to the print(); function above, you can send ZPL commands to qz.

   ```js
    function printZPL() {
        $("#rawLanguage").val("ZPLII");
        var config = getUpdatedConfig();

        var printData = [
            '^XA\n',
            '^FO50,50^ADN,36,20^FDPRINTED USING QZ PRINT PLUGIN ' + qzVersion + '\n',
            { type: 'raw', format: 'visual', data: getPath() + '/assets/img/image_sample_bw.png' },
            '^F5\n',
            '^XZ\n'
        ];

        qz.print(config, printData).catch(displayError);
    }
   ```   

###Base64 printing

With this function, you can send base64 encoded characters/raw commands to qz using "append64".  This will automatically convert provided base64 encoded text into text/ascii/bytes, etc.

   ```js
   function printBase64() {
        var config = getUpdatedConfig();

        var printData = [
            {
                type: 'raw',
                format: 'base64',
                data: 'Ck4KcTYwOQpRMjAzLDI2CkI1LDI2LDAsMUEsMyw3LDE1MixCLCIxMjM0IgpBMzEwLDI2LDAsMywx' +
                'LDEsTiwiU0tVIDAwMDAwIE1GRyAwMDAwIgpBMzEwLDU2LDAsMywxLDEsTiwiUVogUFJJTlQgQVBQ' +
                'TEVUIgpBMzEwLDg2LDAsMywxLDEsTiwiVEVTVCBQUklOVCBTVUNDRVNTRlVMIgpBMzEwLDExNiww'
            }
        ];

        qz.print(config, printData).catch(displayError);
   }
   ```

***