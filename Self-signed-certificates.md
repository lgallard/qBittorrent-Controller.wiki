Due to Google is now more strict in the handling of SSL certificate in Android, they forced developers stop using insecure implementations for self-signed certificates. To accomplish this now you must generate a BouncyCastle Keystore (BKS).

###Generate a self-signed certificate
TODO


###Creating the BKS keystore using Portecle

Portecle is a user friendly GUI application for creating, managing and examining keystores and more. This is the easies way.

You can download Portecle from here

TODO

###Creating the BKS keystore using keytool

Download the latest Bouncy Castle Provider from [here](https://www.bouncycastle.org/latest_releases.html). This examples uses version jdk15on-154

keytool -importcert -v -trustcacerts -file "cacert.pem" -alias ca -keystore "mySrvTruststore.bks" -provider org.bouncycastle.jce.provider.BouncyCastleProvider -providerpath "bcprov-jdk16-145.jar" -storetype BKS -storepass testtest


TODO

###Using the BKS keystore in qBittorrent Controller

TODO

