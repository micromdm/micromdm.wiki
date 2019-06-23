If you already have the [Server.app](https://www.apple.com/macos/server/) with Device Management enabled, you can export the APNS certificate from Keychain Access. 

The certificate looks like APSP:uuid and has a UserID of com.apple.mgmt.XServer:uuid. Do NOT use this certificate for anything other than testing or development. You will have trouble renewing it when it expires.
For development environments, this is a quick option to get a valid APNS cert. 

