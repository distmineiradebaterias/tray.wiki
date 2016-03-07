#Print Server Configuration

## Compatibility
* :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

##Objective
 * Run QZ Tray as a dedicated service, useful for machines that cannot have QZ Tray installed (such as a Terminal Services/Citrix environment and mobile devices).

##Steps
The steps will be the same for each platform, however, the way you regenerate the certificate and install it on the client will vary.

1. [Install QZ Tray](#install-qz-tray)
1. [Re-run the certificate generation](#remove-localhost-bindings)
1. [Move certificates/files to the client](#copy-files-to-client)
1. [Install `qz-tray.crt` on the client](#certificate-installation)
1. [Connect to QZ Tray](#connect-to-qz-tray)
1. [Verify secure connection](#verify-secure-connection)

##Install QZ Tray
Install QZ Tray 1.9.5 or higher onto the server via the desktop installer.  Refer to [this guide](using-qz-tray) if unsure how to do this.

##Remove Localhost Bindings
**Optional Step:** The steps provided in this section illustrate how to create a certificate for a secure (HTTPS) connection.  A connection can be made over HTTP.  If you do not generate a certificate for HTTPS, skip over Step 4 as well.
 
For secure websockets support (HTTPS), QZ Tray generates a certificate for `localhost` traffic at install time called `qz-tray.crt`.  In order for QZ Tray to run on a separate machine, the `hostname` (usually "localhost") must exist in the certificate.  This is an override which is done by running a custom script.

 1. Re-run the certificate generation (`"foo.bar"` is the hostname or IP address that QZ Tray will run on)

   > **Note:**  This will re-generate the `qz-tray.properties`, `qz-tray.crt` and `qz-tray.jks`

   > **Note:** If you require Firefox HTTPS support, Firefox needs to be installed prior to this step.

 1. ***Restart QZ Tray.  This must be done every time you regenerate a certificate.***

  ###Windows
  Open a command prompt **as an administrator** and run the following commands:

  ```cmd
  REM Regenerate the certificate
  cd "%PROGRAMFILES%\QZ Tray\"
  cscript auth\windows-keygen.js . install "foo.bar"
  ```
  ![image](https://cloud.githubusercontent.com/assets/12505463/11433576/d5bae20c-948c-11e5-97a7-c6135c7728ef.png)

  ###Linux
  ```bash
  # Reinstall completely with specified hostname or IP address
  sudo qz-tray-1.9.x.run -- -y "foo.bar"
  ```

  ###Apple
  ```bash
  # Regenerate the certificate
  sudo /Applications/QZ\ Tray.app/auth/apple-keygen.sh install "foo.bar"

  # Optionally, regenerate the Firefox configuration files
  sudo /Applications/QZ\ Tray.app/auth/firefox/firefox-cert.sh install "foo.bar"
  ```

##Copy Files to Client
1. Copy `qz-tray.crt` from the server's QZ Tray installation directory to the client
   > **Note:** Linux stores this in `/opt/qz-tray/`

1.  Copy the `demo` folder for testing (located in `QZ Tray\demo`) from QZ Tray to the client.

1. Optionally, if Firefox support is needed, copy the following files from the Firefox installation directory:
   * These may be located in `C:\Program Files (x86)\Mozilla Firefox\`
     * `defaults/pref/firefox-prefs.js`
     * `firefox-config.cfg`

   > **Note:** If unsure of the location of these files on your system install QZ Tray on a test system and search for them by name.  They are both created by QZ Tray and can safely be overwritten.

*Now that the files have been moved to the client, the rest of the steps can be completed on the client.*

##Certificate Installation
The steps in this section of the tutorial are only necessary if you have regenerated a certificate [Step 3](#remove-localhost-bindings) for HTTPS support.

Certificate installation varies between browsers and platforms.  Distributing a certificate marked for a custom hostname is a manual process which much be done on all workstations requiring HTTPS + QZ Tray.

1. Install `qz-tray.crt` into Trusted Root Certificates

  ###Windows 
  * Double click `qz-tray.crt`
  * Click Install Certificate
  * Local Machine, Next
  * Choose "Trust Root Certificate Authorities" and hit Next

    ![image](https://cloud.githubusercontent.com/assets/12505463/11509674/7eb86174-982d-11e5-9519-27ec456cc02c.png)
  * Click Finish.  If successful, the following screen will appear:

    ![image](https://cloud.githubusercontent.com/assets/12505463/11509765/0ef39b78-982e-11e5-9f68-39425a1624b0.png)

  ###Linux
  ###Mac
  * Double click `qz-tray.crt`
  * Choose System, Add

    ![image](https://cloud.githubusercontent.com/assets/12505463/13585469/f727f34c-e489-11e5-8342-6d9e6ae71996.png)
1.  Import Firefox certificates
Firefox does not allow self-signed certificates to be imported directly, instead a manual import process is needed.

* Overlay the existing Firefox files: 
 ```
 defaults/pref/firefox-prefs.js
 firefox-config.cfg
 ```
 with the ones transferred over from the server

* Again, these may be located in `C:\Program Files (x86)\Mozilla Firefox\`


##Connect to QZ Tray
By default, the `deployQZ();` and `qz.websocket.connect();` functions are bound to `localhost`.  To override this, in 1.9 replace all calls to `deployQZ` in your code with `deployQZ("foo.bar");`. In 2.0, replace all calls to `qz.websocket.connect();` to `qz.websocket.connect({host: "foo.bar"});`.  

`foo.bar` is the hostname or the IP address of the server.

1. Edit `sample.html`

 ###1.9
  * Change `deployQZ()` to `deployQZ("foo.bar")`
 
   ```js
   //deployQZ();
   deployQZ("192.168.1.2");
   ```

 ### 2.0

  * Edit the `startConnection();` function with `qz.websocket.connect({host: "foo.bar"});`
 
  ```js
     //remove config
     function startConnection() {
       if (!qz.websocket.isActive()) {
           updateState('Waiting', 'default');
           
          //remove config and add host: "foo.bar"
           qz.websocket.connect({host: "foo.bar"}).then(function() {
               updateState('Active', 'success');
               findVersion();
           }).catch(handleConnectionError);
       } else {
           displayMessage('An active connection with QZ already exists.', 'alert-warning');
       }
   }
  ```

##Verify Secure Connection
1. Open `sample.html` in Google Chrome
1. Right Click, Inspect Element on the sample page
1. Click the Console tab
1. Verify the secure websocket connection to 8181 succeeds.  

If you did not do steps 2 or 4, a connection will happen on a different port.

 > **Note:** If HTTPS still fails, or you are experiencing long timeouts before a connection is made, a firewall may be blocking the connection.  Try disabling the firewall, or allowing the port on the server.

   ![image](https://cloud.githubusercontent.com/assets/12505463/11510017/78b437ba-982f-11e5-904a-b2f7779ccb8a.png)