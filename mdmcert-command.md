This utility helps obtain a MDM Push Certificate using the Apple Developer MDM CSR option in the enterprise developer portal.

First you must create a vendor CSR which you will upload to the enterprise developer portal and get a signed MDM Vendor certificate. Use the MDM-CSR option in the dev portal when creating the certificate.
The MDM Vendor certificate is required in order to obtain the MDM push certificate. After you complete the MDM-CSR step, copy the downloaded file to the same folder as the private key. By default this will be
mdm-certificates/

    mdmctl mdmcert vendor -password=secret -country=US -email=admin@acme.co

Next, create a push CSR. This step generates a CSR required to get a signed a push certificate.

    mdmctl mdmcert push -password=secret -country=US -email=admin@acme.co

Once you created the push CSR, you mush sign the push CSR with the MDM Vendor Certificate, and get a push certificate request file.

    mdmctl mdmcert vendor -sign -cert=./mdm-certificates/mdm.cer -password=secret

Once generated, upload the PushCertificateRequest file to https://identity.apple.com to obtain your MDM Push Certificate.
Use the push private key and the push cert you got from identity.apple.com in your MDM server.

Here is a listing of all the files in the `mdm-certificates` folder:
```
└── mdm-certificates
    # Push Certificate downloaded from identity.apple.com (final step).
    ├── MDM_\ Acme\ Inc_Certificate.pem 
    # Push Private key from mdmctl mdmcert push
    ├── PushCertificatePrivateKey.key
    # File to upload to identity.apple.com. This is the output from mdmctl mdmcert vendor -sign
    ├── PushCertificateRequest
    # CSR for push certificate. Created by running mdmctl mdmcert push
    ├── PushCertificateRequest.csr
    # CSR and Private key created by the mdmctl mdmcert vendor command in the first step.
    ├── VendorCertificateRequest.csr
    ├── VendorPrivateKey.key
    # Certificate from the enterprise portal. Downloaded after uploading the VendorCertificateRequest.csr for the 
    # MDM-CSR option. 
    └── mdm.cer

```

`MDM_\ Acme\ Inc_Certificate.pem` and `PushCertificatePrivateKey.key` are your push certificate and private key. 