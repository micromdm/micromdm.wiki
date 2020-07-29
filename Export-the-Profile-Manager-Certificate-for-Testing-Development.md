**WARNING** 

Do NOT use this certificate for anything other than testing or development. You will have trouble renewing it when it expires.
For development environments, this is a quick option to get a valid APNS cert. 

**/WARNING**

1. Install macOS Server from the Mac App Store. Costs $20. 
2. Launch Server.app. Under Profile Manager -> Settings (this is just a heading) -> enable "Device communication push notification certificate". 
3. Quit Server.app and export the APNS certificate from Keychain Access.

The certificate looks like APSP:uuid and has a UserID of com.apple.mgmt.XServer:uuid. 

