###Certificates
If you have purchased a premium version of QZ Print, you can follow the steps below for trusted-signing.  Trusted-signing will suppress the print warnings.

 ![image](https://cloud.githubusercontent.com/assets/12505463/8151249/1a16ce4a-12d6-11e5-821e-052513345e71.png)

1. Navigate to https://qz.io/login/
1. Enter in the product key and click **Sign In**

 > **Note:** Make sure there are no blank spaces before or after the product key.

1. Once signed in, you are given two options.  Select QZ Tray.

 ![image](https://cloud.githubusercontent.com/assets/12505463/7996882/6ba55a32-0af3-11e5-9250-68177aeae6b0.png)

1. At the next screen you have the ability to generate a CSR (Certificate Signing Request) and a public/private key pair.

 You may already have a CSR and/or a public/private key pair.  If that is the case, you can upload either of these at this screen.

 If you do not upload anything, a public key, private key, and a certificate will be generated.

1. Fill in the required fields and hit **Submit request**

    ![image](https://cloud.githubusercontent.com/assets/12505463/8027251/4893ef74-0d62-11e5-82e7-eb9f091e714a.png)

1. After a few seconds a new field will appear at the bottom of the page.  Download the public key, private key, and certificate.

 > **Note:** All three downloads will not be available if you provided QZ with a CSR or a public/private key pair.  The public key chain will *always* be provided by QZ.  

 > This key chain will be used by QZ Tray to verify the authenticity of signed messages and to suppress the print warnings.

    ![image](https://cloud.githubusercontent.com/assets/12505463/8027846/bb5af560-0d6d-11e5-97ff-5b94756fcde4.png)

 * **Private Key:** _(qztray_rsa)_ Needed for signing messages.  This allows silent printing.
 * **Public Key:** _(qztray_rsa.pub)_ Not needed for printing, but is used to request new certificates.
 * **Certificate:** _(qztray-cert.x509)_ Used on page load for silent printing.

1. Now at that you have these keys, navigate to [Technical Signing Details](technical-signing-details) for instructions on how to securely sign messages.