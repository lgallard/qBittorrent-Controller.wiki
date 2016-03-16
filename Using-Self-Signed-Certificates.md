Due to Google is now more strict in the handling of SSL certificates in Android, they forced developers stop using insecure implementations for self-signed certificates. To accomplish this now you must generate a BouncyCastle Keystore (BKS) to use self-signed certificates with qBittorrent Controller.

This document explains how to generate the self-signed certificate, how to create a BKS file with that certificate, and how to use it in qBittorrent Controller.

###Self-signed certificate generation

1.  Generate a Private Key

   ```
   openssl genrsa -des3 -out qbserver.key 1024
   ```

2. Generate a CSR (Certificate Signing Request)

   ```
   openssl req -new -key qbserver.key -out qbserver.csr
   ```

   ```
   Country Name (2 letter code) [GB]:US
   State or Province Name (full name) [Berkshire]: FL
   Locality Name (eg, city) [Newbury]:Miami
   Organization Name (eg, company) [My Company Ltd]: None Ltd
   Organizational Unit Name (eg, section) []: Information Technology
   Common Name (eg, your name or your server's hostname) []: your.domain.com
   Email Address []: youremail@domain.com
   Please enter the following 'extra' attributes
    to be sent with your certificate request
   A challenge password []:
   An optional company name []:
   ```

3. Remove Passphrase from Key

   ```
   cp qbserver.key qbserver.key.org
   openssl rsa -in qbserver.key.org -out qbserver.key
   ```

4. Generating a Self-Signed Certificate

   ```
   openssl x509 -req -days 730 -in qbserver.csr -signkey qbserver.key -out qbserver.crt
   ```


###Creating the BKS keystore using Portecle

Portecle is a user friendly GUI application for creating, managing and examining keystores and more. This is the easies way. 

You can download Portecle from here, the follow these steps:


![New Keystore](https://c2.staticflickr.com/2/1645/25843963135_3f150e17fa_z.jpg)



TODO

###Creating the BKS keystore using keytool

Download the latest Bouncy Castle Provider from <a href="https://www.bouncycastle.org/latest_releases.html" target="_blank">here</a>. This examples uses version jdk15on-154

```
wget https://www.bouncycastle.org/download/bcprov-jdk15on-154.jar
```

```
keytool -provider org.bouncycastle.jce.provider.BouncyCastleProvider -providerpath ./bcprov-jdk15on-154.jar -importcert -v -trustcacerts -file qbserver.crt -alias your.domain.com -keystore qbc.bks -storetype BKS -storepass 'testtest'
```

###Using the BKS keystore in qBittorrent Controller

TODO

### References ###
	
* <a href="http://www.akadia.com/services/ssh_test_certificate.html" target="_blank">How to create a self-signed SSL Certificate</a>
* <a href="http://stackoverflow.com/questions/4065379/how-to-create-a-bks-bouncycastle-format-java-keystore-that-contains-a-client-c" target="_blank">How to create a BKS (BouncyCastle) format Java Keystore that contains a client certificate chain</a>
