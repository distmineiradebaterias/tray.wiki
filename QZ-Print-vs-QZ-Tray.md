#QZ Print vs. QZ Tray

##New Functions

| Function                   | Mandatory?         | Purpose                |
|:--------------------------:|:------------------:|:----------------------:|
|[`getCertificate()`](#getcertificate) | :white_check_mark: | Gets public certificate to display trusted message on load of page|
|[`signRequest()`](#signrequest) | :white_check_mark:| Gets private key from server to sign send traffic for trusted signing/silent printing|
|[`qzSocketError(event)`](#) | :x: |                        |
|[`qzSocketClose(event)`](#) | :x: |                        |
|[`qzNoConnection()`](#) | :x: | Calls function to fall back on QZ Print (applet version) if QZ Tray not running| 


Below you will find the two new functions as they appear in the `sample.html` that is provided with the QZ Tray software. If you would like information on how to use our Premium Support (portal) to generate the intermediate certificate and public/private keys, please visit [Generate Certificate](generate-certificate).  If you would like a detailed guide on how to use the two new functions, along with a server-side signing method, please visit [Signing Messages](signing-messages).

#getCertificate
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

#signRequest

1. 

   ```js
   function signRequest(toSign, callback) {
       $.ajax({
           method: 'GET',
           url: '/secure/url/for/sign-message.php?request=' + toSign,
           async: false,
           success: callback // Data returned from ajax call should be the signature
  });
  ```