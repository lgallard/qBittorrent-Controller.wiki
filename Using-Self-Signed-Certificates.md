Due to Google is now more strict in the handling of SSL certificates in Android, they forced developers stop using insecure implementations for self-signed certificates. To accomplish this now you must generate a BouncyCastle Keystore (BKS) to use self-signed certificates with qBittorrent Controller.

This document explains how to generate the self-signed certificate, how to create a BKS file with that certificate, and how to use it in qBittorrent Controller.

### Self-signed certificate generation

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


### Creating the BKS keystore using Portecle

Portecle is a user friendly GUI application for creating, managing and examining keystores and more. This is the easies way. 

You can download Portecle from here, the follow these steps:

![New Keystore](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/portecle_427_25843963135_o.png?raw=true)


<details> 
  <summary> ======= **Click here to see the remaining screenshots** =======</summary>

![BKS](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/portecle_428_25723034052_o.png?raw=true)
![Import Trusted Certificate](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_429_25543273530_o.png?raw=true)
![qbserver.crt](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_430_25843963225_o.png?raw=true)
![Could not establish...](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_431_25213454164_o.png?raw=true)
![Certificate deteails](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_432_25723034162_o.png?raw=true)
![Accept the certificate?](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_433_25817919246_o.png?raw=true)
![Alias](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_434_25217386103_o.png?raw=true)
![Import sucessful](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_435_25843963385_o.png?raw=true)
![Imported certificate](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_436_25843963425_o.png?raw=true)
![Save Keystore](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_437_25817919406_o.png?raw=true)
![Set Keystore Password](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_438_25843963465_o.png?raw=true)
![Save Keystore As](https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/untitled---portecle_439_25843963515_o.png?raw=true)
</details>

### Creating the BKS keystore using keytool

Download the latest Bouncy Castle Provider from <a href="https://www.bouncycastle.org/latest_releases.html" target="_blank">here</a>. This examples uses version jdk15on-154

```
wget https://www.bouncycastle.org/download/bcprov-jdk15on-154.jar
```

```
keytool -provider org.bouncycastle.jce.provider.BouncyCastleProvider -providerpath ./bcprov-jdk15on-154.jar -importcert -v -trustcacerts -file qbserver.crt -alias your.domain.com -keystore qbc.bks -storetype BKS -storepass 'testtest'
```

### Using the BKS keystore in qBittorrent Controller

1. In Settings configure your hostname
2. And then go to Advanced settings
3. In Advanced,  enable the https
4. Then touch on Self-signed certificate keystore

   <img src="https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/qbc-menu_23457569420_o.png?raw=true" alt="Settings" height="693" width="386"/>
   <img src="https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/device-2016-03-16-230718_25728830852_o.png?raw=true" alt="Enable https" height="693" width="386"/>

5. Browse to the directory paths where the keystore was saved
6. Choose the keystore file:

   <img src="https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/device-2016-03-16-230953_25549072170_o.png?raw=true" alt="Download directory" height="693" width="386"/>
   <img src="https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/device-2016-03-16-231131_25728832172_o.png?raw=true" alt="Keystore" height="693" width="386"/>

7. Check you chose the correct keystore file

   <img src="https://github.com/lgallard/lgallard.github.io/blob/master/images/qBController/device-2016-03-16-231225_25823727286_o.png?raw=true" alt="Cert path" height="693" width="386"/>

8. Set your keystore password (or leave it blank if it doesn't apply)


### References ###
	
* <a href="http://www.akadia.com/services/ssh_test_certificate.html" target="_blank">How to create a self-signed SSL Certificate</a>
* <a href="http://stackoverflow.com/questions/4065379/how-to-create-a-bks-bouncycastle-format-java-keystore-that-contains-a-client-c" target="_blank">How to create a BKS (BouncyCastle) format Java Keystore that contains a client certificate chain</a>