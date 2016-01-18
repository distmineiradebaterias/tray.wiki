### Compatibility

* :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Background

QZ Tray is a desktop version of the QZ Print application.  In anticipation of [changes in Google Chrome](http://blog.chromium.org/2014/11/the-final-countdown-for-npapi.html) (dropping support of NPAPI), the QZ Print plugin now offers desktop support via the QZ Tray desktop application.

This tutorial goes over installing, running, and testing QZ Tray.  Navigate to one of the following links if you already have QZ Tray installed and working with the `sample.html` page.

**Certificate Tutorials**

 * [Purchasing/Generating Certificates](generate-certificate)
 * [Renewing a Certificate](certificate-renewal)

**Code Examples**

 * [Bare-bones QZ Tray Example](quickstart)
 * [Technical Signing Details](signing-messages)

###Installing QZ Tray (Windows)

1. [Install Java 7 or higher](https://java.com/en/download) from Oracle's website.

1. Download the appropriate version of QZ Tray for your operating system from the [qz website](https://qz.io/download/).
1. Install, taking the defaults.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975186/6c833c04-0a39-11e5-9ca9-7b9faf3de561.png)

> **Note** to **Firefox** users:
 * Currently, in order for HTTPS to work with Firefox, QZ Tray must be installed (or reinstalled) **AFTER** Firefox.
 * The certificate installation is performed when Firefox is opened, so closing all running versions of Firefox is required for HTTPS support.
  * **Mac** users will need to fully quit Firefox via Command (⌘) + Q.
  * **PortableFirefox** users will have to follow special instructions via the [PortableFirefox Support](portablefirefox-support) page.
 * These steps are required for Windows, Linux and Mac versions of QZ Tray.

***

###Running QZ Tray (Windows)

1. If QZ Tray is installed correctly, an icon will appear in the **System Tray**.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975243/41239558-0a3a-11e5-8bab-7b8935ebfacc.png)

 > **Note:** The install dialogue box will _not_ close on its own.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7996105/07263c1e-0aeb-11e5-87d0-d8b7ed29fe7d.png)

1. A desktop icon is not created by default.  To create one, right click the QZ Tray icon down in the tray.  Then, go to **Advanced > Create Desktop shortcut**

***

###Testing QZ Tray

1. Open install folder via **Tray Icon > Advanced > Open File Location**

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975257/68ed9e76-0a3a-11e5-9bf3-7b63d276b334.png)

1. Open `sample.html` from the demo folder.  By default, this is located in `C:\Program Files\QZ Tray\demo` on Windows.

###QZ Tray 1.9

If you are using QZ Tray 2.0, your `sample.html` page will look like this.

1. When prompted to allow access, click **Allow**

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975320/15e12ed6-0a3b-11e5-87bc-2697b01ba6c3.png)

1. The page should now turn from yellow to gray.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975339/50fa40a2-0a3b-11e5-93f2-f5ae54b04bfa.png)

###QZ Tray 2.0

If you are using QZ Tray 2.0, your `sample.html` page will look like this.

1. When prompted to allow access, click **Allow**

   ![image](https://cloud.githubusercontent.com/assets/12505463/12044980/cd61feba-ae68-11e5-9eea-683187243a1e.png)

1. If the page loaded properly, you will see **"QZ Tray v0"** change to the version of QZ Tray 2.0 you have installed.
   
   ![image](https://cloud.githubusercontent.com/assets/12505463/12045077/91a85638-ae6a-11e5-9c88-54ed9a002a0e.png)

1. Click **Detect Printer**

1. Test a print button: 

 > **Note:** For security reasons, all print requests must be digitally signed.  If they are not, a warning will appear on each print.  For silent printing, a new signing method must be used.  This is further explained in the [Technical Signing Details](signing-messages) page.

###QZ Tray 1.9

 ![image](https://cloud.githubusercontent.com/assets/12505463/7975362/8fbfe292-0a3b-11e5-8f52-4f127a496954.png)

###QZ Tray 2.0

 ![image](https://cloud.githubusercontent.com/assets/12505463/12045104/f8c8e396-ae6a-11e5-8224-0e566648a47e.png)

 