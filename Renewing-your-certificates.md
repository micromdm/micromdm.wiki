# Updating MDM CSR

## Using mdmctl
- run `mdmctl mdmcert vendor -password=PASSWORDHERE -country=yourcountry -email=youremail` to create a new csr and key
- This will create a new VendorPrivateKey.key file and VendorCertificateRequest.csr file in the mdm-certificates folder

## Using openssl alternative
This is useful if for example, you want to re-use your original private keys.
- Create a new CSR with your current private key
 - Do not use a challenge password
 - `openssl req -new -key ./mdm-certificates/VendorPrivateKey.key -out ./mdm-certificates/VendorCertificateRequest.csr`
```
openssl req -new -key ./mdm-certificates/VendorPrivateKey.key -out ./mdm-certificates/VendorCertificateRequest.csr

Enter pass phrase for ./mdm-certificates/VendorPrivateKey.key:
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) []:
State or Province Name (full name) []:
Locality Name (eg, city) []:
Organization Name (eg, company) []:
Organizational Unit Name (eg, section) []:
Common Name (eg, fully qualified host name) []:
Email Address []:

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
```

## Apple Developer Site
- Login to [Apple Developer Site](https://developer.apple.com) with your Apple ID
- Go to `Certificates, Identifiers & Profiles` and click on the `+` button for Certificates.
- Under `Services` select `MDM CSR` and hit the `Continue` button
- Upload the generated CSR and you will now be taken to the download page to download your `mdm.cer` file.
- Override the `mdm.cer` file in the `mdm-certificates` root folder

# Renewing APNs signing certificate
## Using mdmctl
- run `mdmctl mdmcert push -password=PASSWORDGOESHERE -country=yourcountry -email=youremail` to create a new csr and key
- This will create a new `PushCertificatePrivateKey.key` file and `PushCertificateRequest.csr` file in the `mdm-certificates` folder

## Using openssl alternative
This is useful if for example, you want to re-use your original private keys.
- Create a new CSR with your current private key.
 - Do not use a challenge password
 - `openssl req -new -key ./mdm-certificates/PushCertificatePrivateKey.key -out ./mdm-certificates/PushCertificateRequest.csr`

```
openssl req -new -key ./mdm-certificates/PushCertificatePrivateKey.key -out ./mdm-certificates/PushCertificateRequest.csr

Enter pass phrase for ./mdm-certificates/PushCertificatePrivateKey.key:
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) []:
State or Province Name (full name) []:
Locality Name (eg, city) []:
Organization Name (eg, company) []:
Organizational Unit Name (eg, section) []:
Common Name (eg, fully qualified host name) []:
Email Address []:

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
```

## Create the plist for identity.apple.com
### Using mdmctl
- Run `mdmctl mdmcert vendor -sign -cert=./mdm-certificates/mdm.cer -password=PASSWORDGOESHERE`
 - This will create a plist file: `PushCertificateRequest.plist`, using the password and also signing the request with our MDM private key.
### Using an alternative method
Placeholder
### Submit plist to Apple
- Log into identity.apple.com with your Apple ID.
 - **This is the most important part. If you use another Apple ID or create another certificate entry on this page, you will get a new APNs topic, which will break _every_ Apple device in your MDM.**
- Under the service `Mobile Device Management`, there should be a `Renew` button. Click on it.
- Under `Vendor-Signed Certificate Signing Request` click on `Choose File` and enter the `PushCertificateRequest.plist`.
- If successful, you will be taken to a `Confirmation` page where you can download the certificate. Click on the `Download` button.
- You will now have your new `.pem` file for use with MicroMDM