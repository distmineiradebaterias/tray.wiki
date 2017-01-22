### Compatibility
* ⛔️ 2.1 | :white_check_mark: 2.0 | ⛔️ 1.9 | [...](Roadmap)

### Objective
* Create a custom build with your company's logo and information

### Prerequisites 
* White labeling service
  * White labeling is not included in standard support. Please purchase "QZ White-labeling + Support" [from here](https://buy.qz.io/)

* Five images (one SVG formatted and four PNG formatted) for step 2 of [Build QZ Tray](#build-qz-tray)

### Steps

#### Login
Log in to the white label building section of the website


1. Navigate to https://qz.io/login/
1. Enter in the product key and click **Sign In**
1. Once logged in, select **White Label**

#### Build QZ Tray

1. Fill in your company's information.  These fields will be used to replace all references to "QZ" for use in files, directories, and the GUI.

  |Field            |Example     |Description                                                                        |
|-----------------|-------------|----------------------------------------------------------------------------------|
|Application Name         |QZ Tray |main application name appears Control Panel, desktop shortcuts, etc.|
|Application Abbreviation |qz-tray |abbreviated version of your application name (qz-tray.exe, qz-tray.jar, etc.) |
|Vendor Abbreviation      |qz      |short name used for the local data directory (`%APPDATA%\qz`) |
|Company Name        |QZ Industries, LLC |full company name for security dialogues, About Dialogues, and SSL Certificate |
|Website URL              |https://qz.io |company website, shows in the About Dialogue |
|Support Email       |support@qz.io   |email address that appears in the Control Panel, About Dialogue, SSL Certificate |
|City                     |Canastota     |city of business |
|State/Province           |NY            |state/province of business |
|Country                  |US            |country of business |

1. Provide your brand's images. You will need to upload 5 images for the build process.

 |Image                 |Format      |Example |Description |
|----------------------|------------|--------|------------|
|Desktop Icon          |SVG         |![image](https://cloud.githubusercontent.com/assets/12505463/22177361/0a8be446-dfea-11e6-99f3-4a7aa94b2e80.png)          |used for the desktop shortcut |
|System Tray - Default |PNG         |![image](https://cloud.githubusercontent.com/assets/12505463/22177398/91183730-dfea-11e6-855a-aa9b8e80d4fa.png)          |used for the normal system tray icon |
|System Tray - Warning |PNG         |![image](https://cloud.githubusercontent.com/assets/12505463/22177402/aa758372-dfea-11e6-8d58-363474193193.png)          |shows in tray when the software is loading, not ready for use |
|System Tray - Danger  |PNG         |![image](https://cloud.githubusercontent.com/assets/12505463/22177411/d22e29fa-dfea-11e6-84cb-00e2c4916b0e.png)          |shows in tray when the software is in an error state |
|About Dialogue Banner |PNG         |![image](https://cloud.githubusercontent.com/assets/12505463/22177333/7deec12a-dfe9-11e6-9a29-394e7d404fe6.png)          |shows in the About Dialogue

1. Request your build.

 * **Optional:** input your email address if you would like an alert when the build is complete.
 * Click "Run Build" - this process takes around 5 minutes to complete
   * This will create three installers, one for Windows(`*.exe`), Mac(`*.pkg`), and Linux(`*.run`)
    * All builds will be stored in this portal and can be downloaded at any time

     ![image](https://cloud.githubusercontent.com/assets/12505463/22177722/09f29d38-dff2-11e6-9c1e-df4b061e6150.png)
