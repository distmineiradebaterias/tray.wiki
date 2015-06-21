#Using QZ Tray

###Background

QZ Tray is a desktop version of the QZ Print application.  In anticipation of [changes in Google Chrome](http://blog.chromium.org/2014/11/the-final-countdown-for-npapi.html) (dropping support of NPAPI), the QZ Print plugin now offers desktop support via the QZ Tray desktop application beta.

This tutorial goes over installing, running, and testing QZ Tray.  Navigate to one of the following links if you already have QZ Tray installed and working with the `sample.html` page.

 * [Purchasing/Generating Certificates](generating-certificates)
 * [Technical Signing Details](technical-signing-details)
 * [Troubleshooting QZ Tray](troubleshooting-qz-tray)

###Installing QZ Tray (Windows)

1. [Install Java 7 or higher](https://java.com/en/download) from Oracle's website.

1. Download the appropriate version for your operating system from the [qz website](https://qz.io/download/).
1. Install, taking the defaults.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975186/6c833c04-0a39-11e5-9ca9-7b9faf3de561.png)

> **Note** to **Firefox** users:
 * Currently, in order for HTTPS to work with Firefox, QZ Tray must be installed (or reinstalled) **AFTER** Firefox.
 * The certificate installation is performed when Firefox is opened, so closing all running versions of Firefox is required for HTTPS support.
  * **Mac** users will need to fully quit Firefox via Command (⌘) + Q.
 * These steps are required for Windows, Linux and Mac versions of QZ Tray.

***

###Running QZ Tray (Windows)

1. If QZ Tray is installed correctly, an icon will appear in the **Windows System Tray**.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975243/41239558-0a3a-11e5-8bab-7b8935ebfacc.png)

 > **Note:** The install dialogue box will _not_ close on its own.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7996105/07263c1e-0aeb-11e5-87d0-d8b7ed29fe7d.png)

1. A desktop icon is not created by default.  To create one, right click the QZ Tray icon down in the tray.  Then, go to **Advanced > Create Desktop shortcut**

***

###Testing QZ Tray

1. Open install folder via **Tray Icon > Advanced > Open File Location**

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975257/68ed9e76-0a3a-11e5-9bf3-7b63d276b334.png)

1. Open **sample.html** from the demo folder.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975272/9c36bb64-0a3a-11e5-9cdb-07285c64b848.png)

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975291/bd91a152-0a3a-11e5-9d5e-7e5a38a145cc.png)

1. When prompted to allow access, click **Allow**

 > **Note:** This dialog is often hidden behind the browser window.  Click the Tray Icon to bring it to the forefront.  Hitting refresh will prevent proper loading per bug #11

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975320/15e12ed6-0a3b-11e5-87bc-2697b01ba6c3.png)

1. Click **Allow** to allow the web page to interact with QZ Tray.  The page should turn from yellow to gray.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975339/50fa40a2-0a3b-11e5-93f2-f5ae54b04bfa.png)

1. Click **Detect Printer**

1. Test a print button: 

 > **Note:** For security reasons, all print requests must be digitally signed.  If they are not, a warning will appear on each print.  For silent printing, a new signing method must be used.  This is further explained in the [Technical Signing Details](technical-signing-details) page.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975362/8fbfe292-0a3b-11e5-8f52-4f127a496954.png)