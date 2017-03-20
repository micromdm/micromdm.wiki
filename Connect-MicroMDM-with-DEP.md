To connect MicroMDM with DEP, you'll need to create a new virtual server in the DEP portal, and import the necessary credentials to micromdm:

First, extract the public key which you will need to upload when creating a new virtual server:
```
sudo micromdm dep-token -export-public-key /tmp/DEP_Public_key.pem
```

Next, Go to the DEP portal and create the virtual server. You will be prompted to upload the public key. 
Once you successfully create the server, you'll be offered a new download - a `.p7m` file. 

Next, You'll have to import the downloaded `p7m` file somewhere that MicroMDM can access. 

```
sudo micromdm dep-token -import-token /Users/groob/Downloads/my_dep_token.p7m
saved token CK_48dd68d198350f51258e885ce9a5c37ab7f98543c4a697323d75682a6c10a32501cb247e3d
```

If you see a `saved token` message, your MDM server will now be able to sync devices from DEP. 


# Exporting JSON token. 

If you need to interact with DEP directly, there is an option to export the OAUTH token used by the server:
```
sudo micromdm dep-token -export-token /path/to/stoken.json
```

The DEP API is documented by Apple [here](https://developer.apple.com/library/content/documentation/Miscellaneous/Reference/MobileDeviceManagementProtocolRef/4-Profile_Management/ProfileManagement.html#//apple_ref/doc/uid/TP40017387-CH7-SW68) and there are several DEP libraries: 

- Go: https://github.com/micromdm/dep
- Python: https://github.com/bruienne/depy