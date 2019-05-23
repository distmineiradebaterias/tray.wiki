### Compatibility
* :white_check_mark: 2.1 |:white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Objective
Learn the recommended way to install, remove, or upgrade Java

### Background
Oracle [drastically changed their licensing model](https://blogs.oracle.com/java-platform-group/extension-of-oracle-java-se-8-public-updates-and-java-web-start-support) and has stopped providing public updates for Java. The last free Oracle Java update was January 2019.

Because of this change, we have switched all development and testing to [AdoptOpenJDK](https://adoptopenjdk.net/).

* AdoptOpenJDK 11 64-bit with the Hotspot JVM is our recommended version of Java for all platforms.

### Steps

1. [Windows](#windows)
1. [macOS](#macos)
1. [Linux](#linux)

### Windows

1. Make sure QZ Tray and other Java dependent software are closed
   * The easiest way to close QZ Tray is to go to the System Tray > QZ Tray > Exit
   * Check Windows Task Manager for other Java program. Look for `java.exe` or `javaw.exe` in the process name/details.

1. **Optional:** Uninstall all Java versions
   * If you do not require a specific version of Java for another program, it is highly recommended to uninstall all versions currently installed prior to updating
   * To uninstall, go to Control Panel > Programs  > Programs and Features

1. Download AdoptOpenJDK 11 64-bit (HotSpot JVM) [from adoptopenjdk.net](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot)

1. Run the installer (e.g. `OpenJDK11U-jre_x64_windows_hotspot_11.0.3_7.msi`)
   * When asked to select features, you will need to select the Javasoft (Oracle) registry keys for using any version prior to QZ Tray 2.0.10 

      ![image](https://user-images.githubusercontent.com/12505463/58216302-1fc9c400-7ccc-11e9-97ae-3c6c09c34e04.png)

1. Verify the Java version
   * Open a `cmd` prompt and type `java -version`

      ![image](https://user-images.githubusercontent.com/12505463/58216488-c746f680-7ccc-11e9-909b-b31de86e5294.png)

1. Launch QZ Tray
   * If no shortcut has been created, `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\QZ Tray`

### macOS

1. Make sure QZ Tray and other Java dependent software are closed
   * The easiest way to close QZ Tray is to go to the System Tray > QZ Tray > Exit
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

1. Download AdoptOpenJDK 11 64-bit (HotSpot JVM) [from adoptopenjdk.net](https://adoptopenjdk.net/?variant=openjdk11&jvmVariant=hotspot)
 
   > **Note:** If the JDK version is installed, that must be upgraded as well, as QZ Tray defaults to the JDK version.

1. Run the installer and follow the prompts on the screen
   * The download will look similar to `OpenJDK11U-jdk_x64_mac_hotspot_11.0.3_7.pkg`
1. Verify the Java version
   * Open up a terminal and type `java -version`.  This will first return the JDK version on the system.  If JDK is not installed, it will return the JRE version. Whatever version is displayed from this command is the version of Java that QZ Tray will use.
![image](https://user-images.githubusercontent.com/12505463/58216803-f3af4280-7ccd-11e9-8fd4-066b7bb4c18f.png)

1. Test QZ Tray
   * If there is no desktop shortcut, start QZ Tray by going to Applications > QZ Tray
   * Test functionality by [visiting our demo page](https://demo.qz.io/).  Note that this page only works with 2.0 or higher.

1. Launch QZ Tray
 * If there is no desktop shortcut, go to Applications > QZ Tray

### Linux

AdoptOpenJDK has a PPA for Debian, Rhel, and OpenSUSE flavors of Linux. Below are instructions for Ubuntu. AdoptOpenJDK's documentation for other flavors [can be found here](https://medium.com/adoptopenjdk/adoptopenjdk-rpm-and-deb-files-7003ba38144e).

Alternatively, you may download and install AdoptOpenJDK11 [directly from AdoptOpenJDK.net](https://adoptopenjdk.net/releases.html)

1. Make sure QZ Tray and other Java dependent software are closed
   * The easiest way to close QZ Tray is to go to the System Tray > QZ Tray > Exit

1. Add AdoptOpenJDK's PPA and install AdoptOpenJDK11
   ```bash
   # Import AdoptOpenJDK's GPG Key
   wget -qO - https://adoptopenjdk.jfrog.io/adoptopenjdk/api/gpg/key/public | sudo apt-key add -

   # Add the PPA
   sudo add-apt-repository --yes https://adoptopenjdk.jfrog.io/adoptopenjdk/deb/

   # Update the package manager
   sudo apt-get update

   # Install AdoptOpenJDK11
   sudo apt-get install adoptopenjdk-11-hotspot

   ```

1. Verify Java Version

   ```bash
   java -version
   ```
   If the wrong version of Java is displayed, you can use this command to switch

   ```
   sudo update-alternatives --config java
   ```

   ![image](https://user-images.githubusercontent.com/12505463/58195690-8a600d00-7c96-11e9-825c-b6c2b21aecba.png)

1. Launch QZ Tray

   If there is no desktop shortcut:
   * Search for "QZ Tray"
   * Go to `usr/share/applications` and find QZ Tray