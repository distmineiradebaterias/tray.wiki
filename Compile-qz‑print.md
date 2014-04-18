##Contents##

  * [Installing NetBeans](#netbeans)
  * [Downloading GitHub Source](#download-the-source)
  * [Compiling the qz-print plugin](#compile)
  * [Changing the Codebase Parameter](#codebase-parameter)

<img style="align:center;" src="https://cloud.githubusercontent.com/assets/6345473/2742772/3edcc0aa-c709-11e3-9e95-9f54f70a6a76.png">

***

###NetBeans###
========
  1. Download and install the [latest NetBeans](https://netbeans.org/downloads/).<br>
  **Note:** The basic Java SE version is sufficient.<br>
  **Note:** Please note there is an [issue compiling with Ubuntu](https://netbeans.org/bugzilla/show_bug.cgi?id=229236).
  1. Download and install JDK 1.5 from [Oracle archive downloads](http://www.oracle.com/technetwork/java/javasebusiness/downloads/java-archive-downloads-javase5-419410.html#jdk-1.5.0_22-oth-JPR).<br>
  **Note:** Oracle sign-in required.
  1. Launch NetBeans and Register JDK 1.5 with the NetBeans IDE (Tools, Java Platforms, Add Platform).

***

###Download the source###
========
  1. Navigate to the [qz-print project page](https://github.com/qzindustries/qz-print)
  1. Change branch<br>
  **Warning:** Master branch will always be the latest unstable release<br>
  ![image](https://cloud.githubusercontent.com/assets/6345473/2734289/6e97290a-c652-11e3-8ed1-b2b39b2be2dc.png)
  1. Click "Download ZIP"<br>
  ![image](https://cloud.githubusercontent.com/assets/6345473/2734279/43edba02-c652-11e3-822e-f3b8cd457998.png)
  1. Extract contents to `Documents/NetBeansProjects` (create folder as needed)
  1. Note, optionally you may use the git command line (requires a compatible git client installed)
  
  ```
  cd %USERPROFILE%
        // or
  cd ~
        // then
  git clone -b 1.8.0 https://github.com/qzindustries/qz-print.git
  ```

***

###Compile###
========
  1. Launch NetBeans
  1. Open the following projects (Ctrl click to several at once)<br>
    * `qz-print/jssc_xx`
    * `qz-print/pdf_xx`
    * `qz-print/qz-print`<br>
  **Note:** If warned about missing platform, please repeat [NetBeans step 3](#netbeans)<br>
  1. Enable the Output Window: Window, Output
  1. **Compile using self-signed certificate:**
    1. In Project Explorer, click **jssc**<br>
    ![image](https://cloud.githubusercontent.com/assets/6345473/2734599/398c4cdc-c656-11e3-813f-a37aff044b71.png)<br>
    2. Click "Clean and Build" icon<br>
    ![image](https://cloud.githubusercontent.com/assets/6345473/2734530/65b23f8e-c655-11e3-9454-679203d31e01.png)<br>
    **Note:** For each successful build, you should see a success message:<br>
    ![image](https://cloud.githubusercontent.com/assets/6345473/2734723/aa5722a6-c657-11e3-8b61-8b7dae18835c.png)

    1. In Project Explorer, Click **pdf**, click "Clean and Build" icon
    1. In Project Explorer, Click **qz-print**, click "Clean and Build" icon
  1. **Compile using trusted-root certificate:**
    1. Purchase a Code Signing certificate from a Trusted CA.
    1. Create a Java Keystore using an available [online tutorial](http://www.webfarmr.eu/2010/04/import-pkcs12-private-keys-into-jks-keystores-using-java-keytool/).
    1. Create a folder on the desktop called `Code Signing`.
    1. Place the keystore in the `Code Signing` folder.
    1. Create a text file called `private.properties`<br>
    Paste the following lines into private.properties:<br>
    ```
    #TRUSTED CERTIFICATE
    compile.on.save=true
    disable.compile.on.save=false
    do.depend=false
    do.jar=true
    file.reference.javaws.jar=$(user.home}\javaws.jar
    javac.debug=true
    javadoc.preview=true
    jnlp.signing.tsaurl=http://tsa.starfieldtech.com
    jnlp.signing.alias=<INSERT YOUR KEY ALIAS HERE>
    jnlp.signing.keystore=${user.home}/Desktop/Code Signing/<INSERT YOUR TRUSTED KEYSTORE>.ks
    jnlp.signing.keypass=<INSERT YOUR KEYPASS HERE>
    jnlp.signing.storepass=<INSERT YOUR STOREPASS HERE>
    user.properties.file=${user.home}\\AppData\\Roaming\\NetBeans\\8.0\\build.properties
    ```  
    1. Update `private.properties` to reflect the alias, keystore,  keypass, storepass and tsaurl of the Java Keystore file.
    1. Build each project again and look for success message:<br>
    ![image](https://cloud.githubusercontent.com/assets/6345473/2735199/1c943f34-c65d-11e3-9095-ca70c9f21f0c.png)


***

###Codebase Parameter###
========
  1. Java 7u55  displays a warning if the `Caller-Allowable-Codebase` is set to `*`.
  1. Using the File Explorer, edit `manifest.mf`<br>
  ![image](https://cloud.githubusercontent.com/assets/6345473/2735260/e036490a-c65d-11e3-992a-37c1d87175da.png)
  1. Type the names of the allowable domains on the `Caller-Allowable-Codebase` line:<br>
  ```
  Caller-Allowable-Codebase: http://qzinstries.com https://github.com 
  ```
  1. Save and recompile.

***

Your built library will be located in the project directory in a new directory called `dist`.  Launch `sample.html` to test the newly built version.