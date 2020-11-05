### Compatibility 

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Steps

1. Navigate to https://buy.qz.io/myaccount.asp (alternatively, https://buy.qz.io and click "My Account" at the top of the screen)

1. Once signed in click "Buy Now" at the top of the screen.

1. Select **ADD TO CART** on the appropriate product (QZ Premium Support or QZ White-labeling + Premium Support)

   ![image](https://cloud.githubusercontent.com/assets/12505463/22177989/e2de166c-dff8-11e6-98a9-6e31f0a5b258.png)

1. Enter in the desired years you wish to purchase and select **PROCEED TO CHECKOUT**

   ![image](https://cloud.githubusercontent.com/assets/12505463/22177966/4af78a04-dff8-11e6-9c1c-70bdb6eebea7.png)

1. Towards to bottom of the page, there will be a section to add in your current product key.  After putting in your product key, along with all of the other required information, select **CHECKOUT**

   ![image](https://cloud.githubusercontent.com/assets/12505463/10432629/67113084-70da-11e5-982d-1a0611d0a9cd.png)

1. You will be emailed and assigned a new product key.  Any remaining days on your previous certificate will roll into the renewal

1. Log in here https://qz.io/login/ using your newly assigned product key

   ![image](https://cloud.githubusercontent.com/assets/12505463/10434539/223b1ed0-70e8-11e5-96df-3f634cf4851c.png)

1. Select QZ Tray
 
   ![image](https://cloud.githubusercontent.com/assets/12505463/22176739/b2535e5e-dfde-11e6-8759-b38c671e8c55.png)

1.  If you do not need to change any of the information on the certificate from the previous year (e.g. Company Name), it is recommended to click the "Renew certificate" button at the top of the page. This is the easiest option, as only 1 file (digital-certificate.txt) needs to be replaced on the server.

      ![image](https://user-images.githubusercontent.com/12505463/53462309-64b5c580-3a11-11e9-8ebe-e733c5baa421.png)

1. If you need to change any information, check "I don't have a key pair yet. Please generate one for me."

      ![image](https://cloud.githubusercontent.com/assets/12505463/22178497/f17ba772-e005-11e6-9212-151250ed9e5f.png)

   * Fill out the required information, then hit **Submit request**

      ![image](https://cloud.githubusercontent.com/assets/12505463/22178472/21705096-e005-11e6-862b-425e731a68ad.png)

   * After a few seconds a new field will appear at the bottom of the page.  Download the public key, private key, and certificate

      * **Note:** PKCS#12 format is required for .NET, while PEM format is required by most other environments

      ![image](https://user-images.githubusercontent.com/12505463/39555640-cec7468e-4e48-11e8-867b-c1daf2febede.png)

### Replacing Keys

* Use the `private-key.pem` (if generated) and the `digital-certificate.txt` on your website in place of the old copies

   * The private key is generally located in a non-public directory, used by a [signing mechanism (2.0](2.0-signing-messages#supplying-the-signature) | [1.9)](1.9-signing-messages#signing-the-privileged-send-communication).  This is generally referenced in a file named `sign-message.php` or [similar](https://github.com/qzind/tray/tree/2.0/assets/signing).

   * The certificate is generally located in a public directory used by JavaScript on [initial connection (2.0](2.0-signing-messages#loading-the-intermediate-certificate) | [1.9)](1.9-signing-messages#supplying-qz-with-the-intermediate-trusted-certificate).  If it doesn't work properly after being replaced, you can force a reload of the cache by modifying the URL.  e.g. `http://foo/bar/digital-certificate.txt`**`?modify_url`**

   * The public key is not needed for signing and can be saved for next renewal time
