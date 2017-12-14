### Compatibility
* :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Objective
 * Run QZ Tray as a dedicated service, useful for machines that cannot have QZ Tray installed (such as a Terminal Services/Citrix environment and mobile/sandboxed devices such as iOS, Android, ChromeOS).

### Steps
The steps will be the same for each platform, however, the way you regenerate the certificate and install it on the client will vary.

1. [Install QZ Tray](#install-qz-tray)
1. [Connect to QZ Tray](#connect-to-qz-tray)
1. [Re-run the certificate generation](#remove-localhost-bindings)
1. [Move certificates/files to the client](#copy-files-to-client)
1. [Install `root-ca.crt` on the client](#certificate-installation)
1. [Verify secure connection](#verify-secure-connection)

### Install QZ Tray
Install QZ Tray 1.9.5 or higher onto the server via the desktop installer.  Refer to [this guide](using-qz-tray) if unsure how to do this.

### Connect to QZ Tray
By default, the `deployQZ();` and `qz.websocket.connect();` functions are bound to `localhost`.  This can be overridden.   

 > **Note:**`foo.bar` is the hostname of the server.

#### 2.0

* Replace all calls to `qz.websocket.connect();` with `qz.websocket.connect({host: "foo.bar"});`
 
   ```js
   //qz.websocket.connect();
   qz.websocket.connect({host: "192.168.1.2"});
   ```

#### 1.9

* Replace all calls to `deployQZ` with `deployQZ("foo.bar");` 
 
   ```js
   //deployQZ();
   deployQZ("192.168.1.2");
   ```

That's it! At this point, an HTTP connection can be made from a client to the server running QZ Tray.  The steps below illustrate how to establish an HTTPS connection.

### Remove Localhost Bindings
**HTTPS:** The steps provided in this section illustrate how to create a certificate for a secure (HTTPS) connection.  These steps are not needed for connections made via HTTP.
 
For secure websockets support (HTTPS), QZ Tray generates a certificate for `localhost` traffic at install time called `root-ca.crt`.  In order for QZ Tray to run on a separate machine, the `hostname` (usually "localhost") must exist in the certificate.  This is an override which is done by running a custom script.

1. **Optional:** Organizations wishing to use a Trusted CA SSL certificate can do so by [manually shimming](https://github.com/qzind/tray/pull/89#issue-169268163) it into the software.

2. Re-run the certificate generation (`"foo.bar"` is the hostname that QZ Tray will run on)

   > **Note:**  This will re-generate the `qz-tray.properties`, `root-ca.crt` and `qz-tray.jks`

   > **Note:** If you require Firefox HTTPS support, Firefox needs to be installed prior to this step.

   #### Windows
   Open a command prompt **as an administrator** and run the following commands:

   ```cmd
   REM Regenerate the certificate
   cd "%PROGRAMFILES%\QZ Tray\"
   cscript auth\windows-keygen.js . install "foo.bar"
   ```
   ![image](https://cloud.githubusercontent.com/assets/12505463/11433576/d5bae20c-948c-11e5-97a7-c6135c7728ef.png)

   #### Linux
   ```bash
   # Reinstall completely with specified hostname
   sudo qz-tray-1.9.x.run -- -y "foo.bar"
   ```

   #### Mac
   ```bash
   # Regenerate the certificate
   sudo /Applications/QZ\ Tray.app/auth/apple-keygen.sh install "foo.bar"

   # Optionally, regenerate the Firefox configuration files
   sudo /Applications/QZ\ Tray.app/auth/firefox/firefox-cert.sh install "foo.bar"
   ```
4. Restart QZ Tray. ***This must be done every time you regenerate a certificate.***

### Copy Files to Client
1. Copy `root-ca.crt` from the server's QZ Tray installation directory to the client
   > **Note:** Linux stores this in `/opt/qz-tray/`

1.  Copy the `demo` folder for testing (located in `QZ Tray\demo`) from QZ Tray to the client.

1. Optionally, if Firefox support is needed, copy the following files from the Firefox installation directory:
   * These may be located in `C:\Program Files (x86)\Mozilla Firefox\`
     * `defaults/pref/firefox-prefs.js`
     * `firefox-config.cfg`

   > **Note:** If unsure of the location of these files on your system install QZ Tray on a test system and search for them by name.  They are both created by QZ Tray and can safely be overwritten.

* Now that the files have been moved to the client, the rest of the steps can be completed on the client.*

### Certificate Installation

Certificate installation varies between browsers and platforms.  Distributing a certificate marked for a custom hostname is a manual process which much be done on all workstations requiring HTTPS + QZ Tray.

1. Install `root-ca.crt` into Trusted Root Certificates

   #### Windows 
   * Double click `root-ca.crt`
   * Click Install Certificate
   * Local Machine, Next
   * Choose "Trust Root Certificate Authorities" and hit Next

     ![image](https://cloud.githubusercontent.com/assets/12505463/11509674/7eb86174-982d-11e5-9519-27ec456cc02c.png)
   * Click Finish.  If successful, the following screen will appear:

     ![image](https://cloud.githubusercontent.com/assets/12505463/11509765/0ef39b78-982e-11e5-9f68-39425a1624b0.png)

   #### Linux

   * Run the following command to install the certificate

     ```bash
     certutil -d sql:$HOME/.pki/nssdb -A -t TC -n  "QZ Industries, LLC" -i /path/to/root-ca.crt
     ```

   #### Mac
   * Double click `root-ca.crt`
   * Choose System, Add

     ![image](https://cloud.githubusercontent.com/assets/12505463/13585469/f727f34c-e489-11e5-8342-6d9e6ae71996.png)

   * From KeyChain set certificate to "Always Trust".

1.  Import Firefox certificates
Firefox does not allow self-signed certificates to be imported directly, instead a manual import process is needed.

    * Overlay the existing Firefox files with the ones transferred over from the server.
      ```
      defaults/pref/firefox-prefs.js
      firefox-config.cfg
      ```

    * Again, these may be located in `C:\Program Files (x86)\Mozilla Firefox\`

### Verify Secure Connection

1. Open `sample.html` in a browser
1. Right Click, Inspect Element on the sample page
1. Click the Console tab
1. Verify the secure websocket connection to 8181 succeeds.  If a connection is made on a different port, reference the table below

   |Secure (HTTPS)| Insecure (HTTP)|
   |--------------|----------------|
   |8181          | 8182           |
   |8282          | 8283           |
   |8383          | 8384           |
   |8484          | 8485           |

   > **Note:** If HTTPS still fails, or you are experiencing long timeouts before a connection is made, a firewall may be blocking the connection.  Try disabling the firewall, or allowing the port on the server.

   ![image](https://cloud.githubusercontent.com/assets/12505463/11510017/78b437ba-982f-11e5-904a-b2f7779ccb8a.png)