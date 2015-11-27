#Print Server Configuration

##Prerequisites
 * QZ Tray 1.9.5 or higher


##Objective
 * Run QZ Tray as a dedicated service, useful for machines that cannot have QZ Tray installed (such as a Terminal Services/Citrix environment).


##Obstacles
 * **Deploy QZ**
   * By default, the `deployQZ` function is bound to `localhost`.  To override this, replace all calls to `deployQZ` in your code with `deployQZ("foo.bar");`, where "foo.bar" is the hostname or IP address which QZ Tray is running on.

 * **Localhost bindings**
   * For secure websockets support (HTTPS), QZ Tray generates a certificate for `localhost` traffic at install time called `qz-tray.crt`.  In order for QZ Tray to run on a separate machine, the `hostname` (usually "localhost") must exist in the certificate.  This is an override which be done by running a custom script explained below **`###### FIXME ######`**.

 * **Certificate installation**
   * Certificate installation varies between browsers and platforms.  Distributing a certificate marked for a custom hostname is a manual process which much be done on all workstations requiring HTTPS + QZ Tray.  This is outlined further below **`###### FIXME ######`**.

 * **Firefox**
   * Firefox doesn't allow self-signed certificates to be imported directly, instead a manual import process is needed explained below **`###### FIXME ######`**.



##Steps
 1. Install QZ Tray via the desktop installer
 2. Re-run the certificate generation (`"foo.bar"` is the hostname or IP address that QZ Tray will run on)

   > **Note:**  This will re-generate the `qz-tray.properties`, `qz-tray.crt` and `qz-tray.jks`
   > **Note:** If you require Firefox HTTPS support, Firefox needs to be installed prior to this step.

   ###Windows
  * Open a command prompt as an administrator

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

 3. Copy the following files from the QZ Tray installation directory
   * `qz-tray.properties`, `qz-tray.crt` and `qz-tray.jks`
   > **Note:*** Linux stores these files in `/opt/qz-tray/`

 4. Optionally, if Firefox support is needed, copy the following files from the Firefox installation directory:
   * `defaults/pref/firefox-prefs.js`
   * `firefox-config.cfg`

   > **Note:** If unsure of the location of these files on your system install QZ Tray on a test system and search for them by name.  They are both created by QZ Tray and can safely be overwritten.

**Testing `###### FIXME ######`**

 1. Copy `demo` folder from QZ Tray to a separate test PC.
 2. Edit `sample.html`, change `deployQZ()` to `deployQZ("foo.bar")` where "foo.bar" is the hostname or IP address which is running QZ Tray.
 2. Install `qz-tray.crt` into Trusted Root Certificates (this process will vary depending on platform)
 3. Open Google Chrome
 4. Right Click, Inspect Element on the sample page
 5. Click the Console tab
 6. Verify the secure websocket connection to 8181 succeeds.