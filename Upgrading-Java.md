### Compatibility
* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Objective
Learn the recommended way to install, remove, or upgrade Java

### Steps

1. [Windows](#windows)
1. [macOS](#macos)
1. [Linux](#linux)

### Windows

1. Make sure QZ Tray and other Java dependent software are closed
   * The easiest way to close out of QZ Tray is to go to the System Tray > QZ Tray > Exit
   * Check Windows Task Manager for other Java programs.  Look for `java.exe` or `javaw.exe` in the process name/details.
1. **Optional:** Uninstall all Java versions
   * If you do not require a specific version of Java for another program, it is highly recommended to uninstall all versions currently installed prior to updating
   * To uninstall, go to Control Panel > Programs  > Programs and Features
1. Download the Java [offline installer here](https://java.com/en/download/manual.jsp)
   * If on a 64-bit operating system, you may have both 32-bit and 64-bit Java versions installed.  If this is the case, make sure to download and install both versions
   * You can check for 32-bit installations by verifying if there is a Java folder in `C:\Program Files (x86)`
1. Run the installer(s) and follow the prompts on the screen
   * The installer will look similar to `jre-8u91-windows-x64.exe`
   * If you did not follow step 2, you may be prompted to uninstall out-of-date versions of Java.  If you are certain you do not need the older versions, it is recommended to uninstall.

     ![image](https://cloud.githubusercontent.com/assets/12505463/16134743/fc7a0756-33ec-11e6-8fec-0d82098df0cc.png)

1. Verify the Java version
   * Go to the start menu and search for "Java" > open "Configure Java" > Click "About..."
   * Alternatively, you can open a Command Prompt and type `java -version`

     ![image](https://cloud.githubusercontent.com/assets/12505463/16134934/33555860-33ee-11e6-8902-84cc9f445141.png)

1. Test QZ Tray
   * If no shortcut has been created, launch the software by going to `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\QZ Tray`
   * Test functionality by [visiting our demo page](https://demo.qz.io/).  Note that this page only works with 2.0 or higher.

### macOS

1. Make sure QZ Tray and other Java dependent software are closed
   * The easiest way to close out of QZ Tray is to go to the System Tray > QZ Tray > Exit
1. **Optional:** Uninstall all Java versions
   * If you do not require a specific version of Java for another program, it is highly recommended to uninstall all versions currently installed prior to updating
   * Open a terminal (found in Applications > Utilities) and type the following commands:

     ```bash
     sudo rm -fr /Library/Internet\ Plug-Ins/JavaAppletPlugin.plugin \
     sudo rm -fr /Library/PreferencePanes/JavaControlPanel.prefpane \
     sudo rm -rf /Library/LaunchAgents/com.oracle.java.Java-Updater.plist \
     sudo rm -rf /Library/PrivilegedHelperTools/com.oracle.java.JavaUpdateHelper \
     sudo rm -rf /Library/LaunchDaemons/com.oracle.java.Helper-Tool.plist \
     sudo rm -rf /Library/Preferences/com.oracle.java.Helper-Tool.plist

     # Change for jdk version
     # AdoptOpenJDK is found in /Library/Java/JavaVirtualMachines/adoptopenjdk
     sudo rm -rf /Library/Java/JavaVirtualMachines/jdk<version>.jdk
     ```

1. Download the Java [offline installer here](https://java.com/en/download/manual.jsp)
 
   > **Note:** If JDK is installed, that must be upgraded, as QZ Tray defaults to the JDK version. Download the [JDK installer here](http://www.oracle.com/technetwork/java/javase/downloads). 

1. Run the installer and follow the prompts on the screen
   * The download should look similar to`jre-8u111-macosx-x64.dmg` or `jdk-8u111-macosx-x64.dmg`
1. Verify the Java version
   * Open up a terminal and type `java -version`.  This will first return the JDK version on the system.  If JDK is not installed, it will return the JRE version. Whatever version is displayed from this command is the version of Java that QZ Tray will use.

1. Test QZ Tray
   * If there is no desktop shortcut, start QZ Tray by going to Applications > QZ Tray
   * Test functionality by [visiting our demo page](https://demo.qz.io/).  Note that this page only works with 2.0 or higher.

### Linux

1. Make sure QZ Tray and other Java dependent software are closed
   * The easiest way to close out of QZ Tray is to go to the System Tray > QZ Tray > Exit

1. Download and install Java

   #### Using the Terminal
   If running Ubuntu or Linux Mint, Oracle Java 8 can be installed via the command line by adding a repository from the [WEB UPD8 team](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)

   * Add the repository
     ```
     sudo add-apt-repository ppa:webupd8team/java
     ```
   * Update the package manager
     ```
     sudo apt-get update
     ```
   * Install Oracle Java 8
     ```
     sudo apt-get install oracle-java8-installer
     ```
   #### Installing from Oracle

   * Download the Java [offline installer here](https://java.com/en/download/manual.jsp)

   * Move the tarball to the directory you want to install Java, then move to that directory
     ```
     sudo cp jre-8u91-linux-x64.tar.gz /usr/bin/java && cd /usr/bin/java
     ```

   * Unpack the tarball and install java
     ``` 
     tar zxvf jre-8u91-linux-x64.tar.gz
     ```

   #### Install OpenJDK 11 

      ```bash
      sudo add-apt-repository ppa:openjdk-r/ppa \
      && sudo apt-get update -q \
      && sudo apt install -y openjdk-11-jdk
      ```

   #### Install AdoptOpenJDK

   * Follow the [steps here to add a PPA](https://github.com/rpardini/adoptopenjdk-deb-installer#for-ubuntu)
   * Switch using `sudo update-alternatives --config java`





1. Verify the Java Version

   * On the command line

     ```
     java -version
     ```

   * If the wrong version of Java is displayed, you can use this command to switch

     ```
     sudo update-alternatives --config java
     ```

     ![image](https://cloud.githubusercontent.com/assets/12505463/16173422/53bde5e0-356f-11e6-8235-0122a7371b87.png)

1. Test QZ Tray

   If there is no desktop shortcut:
    * Search for "QZ Tray" or go to `usr/share/applications` and find QZ Tray
    * Test functionality by [visiting our demo page](https://demo.qz.io/).  Note that this page only works with 2.0 or higher.