Below you will find the five new functions as they appear in the `sample.html` that is provided with the QZ Tray software. 
 * Information on how to use our Premium Support [portal](https://qz.io/login/) to generate the intermediate certificate and public/private keys can be found [here](generate-certificate).  
 * A detailed guide on how to sign messages to achieve silent printing can be found [here](signing-messages).

##New Functions

| Function                   | Mandatory?         | Purpose                |
|:--------------------------:|:------------------:|:----------------------:|
|[`getCertificate()`](#getcertificate) | :white_check_mark: | Gets public certificate to display trusted message on load of page|
|[`signRequest()`](#signrequest) | :white_check_mark:| Calls a custom server-side signing function. See usage below. |
|[`qzSocketError(event)`](#qzsocketerror) | :x: |                        |
|[`qzSocketClose(event)`](#qzsocketclose) | :x: |                        |
|[`qzNoConnection()`](#qznoconnection) | :x: | Calls function to fall back on QZ Print (applet version) if QZ Tray not running| 

##qz-websocket.js

 1. There's a new script, `qz-websocket.js` used for communication between the JavaScript API and the desktop application.

   ```html
   <script type="text/javascript" src="js/qz-websocket.js"></script>
   ```


 1. The function `deployQZ` is still used, but has been re-purposed to deploy a WebSocket wrapper object.
 1. To deploy the `qz` object using WebSockets, call `deployQZ` directly
   ```
   deployQZ();   // sets up the global "qz" object, calls qzReady() when finished
   ```

 > **Note:** For backward compatibility with mixed environments, we have provided a fallback function `deployQZApplet`.  This is not required for QZ Tray and is offered as a fallback mechanism for customers still using the NPAPI method.



##getCertificate
The certificate can be provided through an $.ajax function, or can be pasted directly into the page (this is a public certificate). The certificate is only for the initial load.  

1. **AJAX method**

   ```js
   function getCertificate(callback) {
       $.ajax({
          method: 'GET',
          url: 'assets/auth/public-key.txt',
          async: false,
          success: callback // Data returned from ajax call should be the site certificate
   });
   ```

2. **Non-AJAX method**

 Below is just a small sample of a what the public and intermediate key would look like.
   ```js
   function getCertificate(callback) {
       callback("-----BEGIN CERTIFICATE-----\n" +
           "MIIFAzCCAuugAwIBAgICEAIwDQYJKoZIhvcNAQEFBQAwgZgxCzAJBgNVBAYTAlVT\n" +
   ```

##signRequest

1. This function is responsible for calling a custom script that performs the server-side signing.  The signing can be done in a variety of different languages. Several examples are provided with the software here: `QZ Tray\demo\assets\signing`

 * [PHP](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.php)
 * [Ruby](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.rb)
 * [Python](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.py)
 * [JavaScript](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.js)
 * [C#](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.cs)
 * [JSL](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.jsl)
 * [Java](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.java)
 * [ASP](https://github.com/qzind/qz-print/blob/1.9/assets/signing/sign-message.asp)

   ```js
   function signRequest(toSign, callback) {
       $.ajax({
           method: 'GET',
           url: '/secure/url/for/sign-message.php?request=' + toSign,
           async: false,
           success: callback // Data returned from ajax call should be the signature
  });
  ```

***

##qzSocketError

   ```js
   function qzSocketError(event) {
       document.getElementById("qz-status").style.background = "#F5A9A9";
       console.log('Error:');
       console.log(event);

       alert("Connection had an error:\n"+ event.reason);
   }
   ```

***

##qzSocketClose

   ```js
   function qzSocketClose(event) {
       document.getElementById("qz-status").style.background = "#A0A0A0";
       console.log('Close:');
       console.log(event);

       alert("Connection was closed:\n"+ event.reason);
   }
   ```

***

##qzNoConnection

   ```js
   function qzNoConnection() {
       alert("Unable to connect to QZ, is it running?");

       //run deploy applet After page load
       var content = '';
       var oldWrite = document.write;
       document.write = function(text) {
           content += text;
       };
       deployQZApplet();

       var newElem = document.createElement('del');
       newElem.innerHTML = content;

       document.write = oldWrite;
       document.body.appendChild(newElem);
   }
   ```