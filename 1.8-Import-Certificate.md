This tutorial will demonstrate how to import the certificate that is supplied with the free version of qz-print into Java, and how to properly load the applet within the browser. These steps will allow the sample.html page to properly display.

* [Step 1 - Extracting the Zip File](#extracting-the-zip-file)
* [Step 2 - Importing the Certificate](#importing-the-certificate)
* [Step 3 - Loading the Applet](#loading-the-applet)

***
#How to Import Certificates into Java
###Extracting the Zip File

The certificates _must_ be extracted from their zip file before they can be imported into Java.

1. Open up the file

1. Unzip the file [`qz-free certs.zip`](https://github.com/qzind/qz-print/releases/download/v1.9.0/qz-free.certs.zip) by extracting it to a desired location.  In this example, we are extracting the files to the same directory.

    ![image](https://cloud.githubusercontent.com/assets/12505463/7731534/16f6308e-feef-11e4-8bc8-36ce333ba13c.png)

Once extracted, the certificate file `qz-free.csr` is ready to be imported into Java.

***

###Importing the Certificate
1. Go to the Start Menu ![image](https://cloud.githubusercontent.com/assets/12505463/7731507/e9f267ba-feee-11e4-8ca9-3268111d7223.png) and type **java** in the search bar.

    ![image](https://cloud.githubusercontent.com/assets/12505463/7731551/37cc5cf2-feef-11e4-8fcf-cde6860bc4b6.png)

1. Find the **Configure Java** option and click on it.  

    ![image](https://cloud.githubusercontent.com/assets/12505463/7731579/5ddc46f0-feef-11e4-9a66-f6ea5cb6018e.png)

1. Go to the **Security** tab and click **Manage Certificates**.  

    ![image](https://cloud.githubusercontent.com/assets/12505463/7731621/9e28a03c-feef-11e4-8760-9ad59b5f7990.png)

1. Change the **Certificate Type** to **Signer CA**, and click on **Import**.  

    ![image](https://cloud.githubusercontent.com/assets/12505463/7731696/29ee2dc6-fef0-11e4-9193-bedf2be30b45.png)

1. Navigate to the file location where we extracted the `qz-free certs` file to.  

1. When you open the file you see a file called `qz-free.csr`.  

    ![image](https://cloud.githubusercontent.com/assets/12505463/7731732/72238f5a-fef0-11e4-8484-df080a4299cd.png)

1. Select **Open** and you should see the following screen:  

    ![image](https://cloud.githubusercontent.com/assets/12505463/7732058/00cd716a-fef3-11e4-9bea-9063b65e1133.png)

If you see the certificate Tres Finocchario you have successfully imported the certificate!

***

#Loading the Applet

1. Navigate to `\qz-print\dist` and open the `sample.html` file.

    ![image](https://cloud.githubusercontent.com/assets/12505463/7927245/8131661a-08ab-11e5-9983-d677920e0821.png)

1. Click **Run** when the Java screen appears.

    ![image](https://cloud.githubusercontent.com/assets/12505463/7927292/15053eca-08ac-11e5-8180-936685864671.png)

1. Click **Allow** when the Security Warning screen apppears.

    ![image](https://cloud.githubusercontent.com/assets/12505463/7927332/8f06a204-08ac-11e5-8642-25e8f1a192c9.png)

1.  After hitting allow, the webpage should turn from pale yellow to gray.  If your page is displaying properly, it will look like the image below.

 >**Note:** If at anytime the Java screen prompts do not appear, check your task bar for a Java icon. ![image](https://cloud.githubusercontent.com/assets/12505463/7927385/17e8beb8-08ad-11e5-857b-ba33c2f58c07.png)

    ![image](https://cloud.githubusercontent.com/assets/12505463/7927402/4f9a8788-08ad-11e5-9828-5fc31d112014.png)

That's it.  At this point, the applet is properly running in your browser and you are ready to move on to [Getting Started](getting-started) tutorial, which demonstrates the code behind qz-print.