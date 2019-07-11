### Compatibility

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Background

There are many ways of printing Asian fonts on a Zebra printer. One method is to use the Andale font pack, which supports over 51,900 characters, and is capable of supporting multiple languages (such as Traditional/Simplified Chinese, Japanese, Korean, and others). Andale fonts are added to the printer along with encoding files using a direct communication method such as the Zebra Setup Utilities.

### Using Zebra Setup Utilities (ZSU) to Install Fonts
To install files on a Zebra printer, the [Zebra Setup Utilities](https://www.zebra.com/us/en/support-downloads/printer-software/printer-setup-utilities.html) may be used to send files and communicate directly to the printer.

***Note: Zebra Setup Utilities is Windows only.***


### Requirements:
- A supported Windows PC
- A supported Zebra Printer
- Download and install [Zebra Setup Utilities](https://www.zebra.com/us/en/support-downloads/printer-software/printer-setup-utilities.html)
- Andale Font Pack (or other font pack) -- this includes:
    - Andale .ZPL font file - sent to the printer and stored in Flash memory
    - Andale .TTF font file - installed on the PC
    - Encoding file (.ZSE) - sent to the printer and stored in Flash memory


### Procedure:
1. Open the Zebra Setup Utilities software.

2. Select the desired printer from the Installed Printer list.

3. Select the Open Printer Tools button.

4. On the Tools window, select the Action Tab.

5. From the list of actions, select Send File. When selected, the Command Description updates and a text box with a browse button (...) displays.

6. Select the browse button (...) to navigate to the location of the Andale font pack. Select the Encoding file (.ZSE) to send and select the Open button to populate the path in the text box.
    * GB.ZSE for Simplified Chinese
    * BIG5.ZSE for Traditional Chinese
    * JIS.ZSE for Japanese
    * UHANGUL.ZSE for Korean <br>

7. Select the Send button to send the file to the printer.

8. Repeat Steps 6 and 7 to send the Andale .ZPL font file.
    * Andale_simplified.ZPL for Simplified Chinese
    * Andale_traditional.ZPL for Traditional Chinese
    * Andale_japanese.ZPL for Japanese
    * Andale_korean.ZPL for Korean <br>


9. Install the Andale .TTF font file on the PC.
    * ANMDS.TTF for Simplified Chinese
    * ANMDT.TTF for Traditional Chinese
    * ANMDJ.TTF for Japanese
    * ANMDK.TTF for Korean <br>


10. Verify the files were sent to the printer correctly by opening direct communication with the printer and sending the following ZPL command string to return the entire E: Flash memory contents: `^XA^HWE:*.*^XZ`

***Note: The Zebra Setup Utilities may be used for direct communication by selecting the Open Communication With Printer button from the main screen. This opens the Direct Communication window, which is divided into an upper and lower window. Enter the command in the upper window, select the Send to Printer button (or press F5 on the keyboard), and the results of the command are displayed in the lower window.***


11. Once the files are added to the printer, the font needs a letter/numeric font assignment to be used in the ZPL format for printing. To do this, the Font Assignment command, ^CW, is used.
    * Open direct communication with the printer and send the following ZPL command string: `^XA^CW1,E:ANMDS.TTF ^XZ`. Replace the `1` after `^CW` with your desired letter/number reference.

***Note: The printer will not permanently store the Font Assignment command (^CW) or Encoding table command (^SE) -- if the printer powers off, these settings are lost. Send both of these commands at the beginning of every format or you can use an Autoexec file, which automatically sends these settings when the printer is powered on:*** `^XA^DFE:AUTOEXEC.ZPL^CW1,E:ANMDS.TTF^SEE:GB.DAT^XZ`


12. With the font and encoding file installed on the printer, you're ready for a test print with QZ Tray. Head over to our [Raw Encoding](https://qz.io/wiki/raw-encoding#zpl-simplified-chinese) page to view Simplified Chinese ZPLII example code.