#QZ Print vs. QZ Tray

##New Functions

| Function             | Purpose | Mandatory?             |
|:--------------------------:|:-------:|:----------------------:|
|[`getCertificate()`](#)     |         | :white_check_mark:     |
|[`signRequest()`](#)        |         | :white_check_mark:     |
|[`qzSocketError(event)`](#) |         | :x:                    |
|[`qzSocketClose(event)`](#) |         | :x:                    |
|[`qzNoConnection()`](#)     |         | :x:                    |

Code-wise, there are two new functions that have been added to QZ Tray to provide silent printing.  These two new functions are `getCertificate` and `signRequest`. 

 * `getCertificate` is used to grab your intermediate certificate (public certificate) to display a trusted message on load of the page.

 * `signRequest` is used to grab your private key from a webserver to sign send information.  When properly signed, print warnings can be suppressed.

Below you will find the two new functions as they appear in the `sample.html` that is provided with the QZ Tray software. If you would like information on how to use our Premium Support (portal) to generate the intermediate certificate and public/private keys, please visit [Generate Certificate](generate-certificate).  If you would like a detailed guide on how to use the two new functions, along with a server-side signing method, please visit [Signing Messages](signing-messages).

###Providing the Certificate
The certificate can be provided through an $.ajax function, or can be pasted directly into the page (this is a public certificate). The certificate is only for the initial load.  

1. `getCertificate` AJAX method

   ```js
   function getCertificate(callback) {
       $.ajax({
          method: 'GET',
          url: 'assets/auth/public-key.txt',
          async: false,
          success: callback // Data returned from ajax call should be the site certificate
   });
   ```

2. `getCertificate` Non-AJAX method

 Below is just a small sample of a what the public and intermediate key would look like.
   ```js
   function getCertificate(callback) {
       callback("-----BEGIN CERTIFICATE-----\n" +
           "MIIFAzCCAuugAwIBAgICEAIwDQYJKoZIhvcNAQEFBQAwgZgxCzAJBgNVBAYTAlVT\n" +
   ```

###Signing Messages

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