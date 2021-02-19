**WARNING**

**Do NOT use this certificate for anything other than testing or development. You will have trouble renewing it when it expires.**

**For development environments, this is a quick option to get a valid APNS cert.**

**/WARNING**

Prerequisites: Follow the MicroMDM Quickstart Guide until you see the section heading **Configure an APNS certificate** and then continue here:

1. Install macOS Server from the Mac App Store. Costs $20. 

2. Launch Server.app. Under Profile Manager -> Settings (this is just a heading) -> enable "Device communication push notification certificate". 

3. Quit Server.app and export the APNS certificate private key from Keychain Access in .p12 format. Keychain Access will prompt you to set a password on the key. Set the password to something secure and remember it. You will use it in step #5.

![](https://imgur.com/a/dlcdbfR)

**Note: The certificate looks like APSP:uuid and has a UserID of com.apple.mgmt.XServer:uuid**.

4. Run `./mdmctl mdmcert vendor -password=$YOUR_PASSWORD -country=US -email=$YOUR_EMAIL`. This will generate `mdm-certificates/mdm-certificates/VendorPrivateKey.key`, among other files.

5. Run `./mdmctl mdmcert upload -cert ~/micromdm/push_cert_key.p12 -private-key mdm-certificates/VendorPrivateKey.key -password $password`. `$password` here is the password you created in step #3. 

6. ```curl -u "micromdm:$YOUR_MICROMDM_API_PASSWORD" "https://$SERVER_URL/push/$UUID"``` should now succeed :) 
