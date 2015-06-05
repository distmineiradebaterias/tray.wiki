#Migrating from qz-print to qz-tray

###What is the difference between qz-print and qz-tray?
 * qz-tray uses websockets to communicate to the browser without the use of NPAPI.  In order for qz-print to work, NPAPI **must** be enabled in the web browser to work.  This is a concern because Google (Chrome) has disabled NPAPI in a recent update.  NPAPI can be re-enabled, but this ability will be blocked later this year (sometime around September).

###What are the system requirements?
 * **Operating System:** Windows (XP, 7, 8)
                  Mac (Yosemite)
                  Linux (Ubuntu)

 **Web Browser:** Internet Explorer, Chrome, Firefox

 **Java Version:** 

###How much does qz-tray cost?
 * The cost of a certificate for qz-tray is $312 annually.  The certificate is valid for one year and must be repurchased.

###Can a new version be installed on top of an old version?
 * Yes, installation of a new version will succeed even if an older version is present and or running.

###Does qz-tray support SSL?
 * Yes, qz-tray currently supports SSL in Chrome, Internet Explorer, and Firefox.  Mac and Linux browsers are currently being tested.
