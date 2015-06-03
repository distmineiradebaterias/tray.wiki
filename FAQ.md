#Migrating from qz-print to qz-tray

1. [What is the difference between qz-print and qz-tray?](#what-is-the-difference-between-qz-print-and-qz-tray)

1. [Which operating systems are supported by qz-tray?](#which-operating-systems-are-supported-by-qz-tray)

1. [How much does qz-tray cost?](#how-much-does-qz-tray-cost)

1. [Can a new version be installed on top of an old version?](#can-a-new-version-be-installed-on-top-of-an-old-version)

1. [Does qz-tray support SSL?](#does-qz-tray-support-ssl)

1. [How do I become a beta tester?](#How-do-i-become-a-beta-tester)


***

###What is the difference between qz-print and qz-tray?
qz-tray uses websockets to communicate to the browser without the use of NPAPI.  In order for qz-print to work, NPAPI **must** be enabled in the web browser to work.  This is a concern because Google (Chrome) has disabled NPAPI in a recent update.  NPAPI can be re-enabled, but this ability will be blocked later this year (sometime around September).

###Which operating systems are supported by qz-tray?
 * **Windows* XP or higher.  Tested with XP, 7, 8.
 * **Mac* OSX 10.7 or higher.  Tested with Lion, Yosemite.
Windows (XP, 7, and 8), Mac, and Linux (Ubuntu) are all supported. Windows XP requires a manual installation step that is explained at install time.

###How much does qz-tray cost?
The cost of a certificate for qz-tray is $300 annually.  The certificate is valid for one year and must be repurchased.

###Can a new version be installed on top of an old version?
Yes, installation of a new version will succeed even if an older version is present and or running.

###Does qz-tray support SSL?
Yes, qz-tray currently supports SSL in Chrome, Internet Explorer, and Firefox.  Mac and Linux browsers are currently being tested.
