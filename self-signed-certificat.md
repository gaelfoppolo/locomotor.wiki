# Self Signed Certificat

This project uses **HTTPS** to exchange between the client and the server. In a testing environment, it can be useful to use self signed certificat instead of using a real certificat. In order to achieve this, **2 files are necessary**. The first one contains the server private key, the other is the public key used by the clients.

## Generating the private key

The first step is to generate the **private key** and store it in a keystore. The keystore format prefered in this project is _pkcs12_.

To create the key and store it in a pkcs12 file using the java key managing tool, use the following command:

`keytool -genkey -alias localhost -keystore privateKey.pfx -storepass yourSuperPassword -validity 365 -keyalg RSA -keysize 2048 -storetype pkcs12`

To the "first and last name" question, answer with _localhost_ (to be sure, answer _localhost_ to all the questions).

## Exporting the certificate

In order to get the **public key**, you will need to export the certificate. To do so, use the following command:

`keytool -export -alias localhost -keystore privateKey.pfx -rfc -file certificate.cer -storetype pkcs12`

This certificate will then be stored into another keystore (the one used by the client). Once the certificate is added to the keystore, the _certificate.cer_ file is no longer needed and can be deleted.

## Importing the certificate to the user keystore

In ordre to import the certificate in the user keystore, use the following command:

`keytool -import -v -trustcacerts -alias localhost -file certificate.cer -keystore clientKey.pfx`

When prompted whether you want to trust this certificate or not, answer yes. From now on, the communication between the client and the server should work as expected.