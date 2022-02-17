 [Bootstrap Tokens](https://support.apple.com/guide/deployment/use-secure-and-bootstrap-tokens-dep24dbdcf9e/web) were introduced in macOS 10.15 and their use has been expanded in later versions.

Bootstrap Tokens enable things like:

* Automatic Secure Tokens for users
* MDM Software Updates
* Allowing kext installation on Apple Silicon devices
* MDM "Erase All Content & Settings"

More features are expected to be tied to the Bootstrap Token in the future.

# MicroMDM Bootstrap Token Support

Bootstrap Token support was added to MicroMDM in [version 1.9](https://github.com/micromdm/micromdm/releases/tag/v1.9.0) and NanoMDM [version 0.2](https://github.com/micromdm/nanomdm/releases/tag/v0.2.0). 

## New Deployments

If MicroMDM is being deployed for the first time (i.e. creating a new database) with version 1.9 or newer, Bootstrap Tokens are already supported by default and will be escrowed automatically upon device enrollment.

## Pre-existing Deployments

If the MicroMDM database was created by a version before 1.9, the enrollment profile will need to be updated to advertise Bootstrap Token support:

```bash
# get existing profile from MicroMDM
mdmctl get profiles -id com.github.micromdm.micromdm.enroll -f ./enroll.mobileconfig
# strip signature if profile is unsigned
openssl smime -inform DER -verify -in enroll.mobileconfig -noverify -out enroll.unsigned.mobileconfig
# add com.apple.mdm.bootstraptoken capability
```
```diff
         <key>ServerCapabilities</key>
         <array>
           <string>com.apple.mdm.per-user-connections</string>
+          <string>com.apple.mdm.bootstraptoken</string>
         </array>
         <key>ServerURL</key>
```
```bash
# reupload profile to MicroMDM (with signing)
mdmctl apply profiles -cert ./signing_cert.p12 -sign -f enroll.unsigned.mobileconfig
# or without signing
mdmctl apply profiles -f enroll.unsigned.mobileconfig
```

### Updating Clients

This will add Bootstrap Token support for any newly enrolled clients, but existing clients will need to receive the new profile via the InstallProfile command. The [install_profile script](https://github.com/micromdm/micromdm/blob/main/tools/api/commands/install_profile) may be helpful here.

# Troubleshooting

To run these commands, you'll need a user with a Secure Token. The first user created on a device will be given a Secure Token. Once Bootstrap Tokens are working, all users should get a Secure Token when they sign in the first time after the Bootstrap Token is escrowed.

**To check if a user has a Secure Token, run:**

```bash
sudo sysadminctl -secureTokenStatus <username>
```

You should see the output:

```bash
[...] Secure token is ENABLED for user <username>
```

**To check if Bootstrap Tokens are working properly, run:**

```bash
sudo profiles validate -type bootstraptoken
```

You'll be prompted for the username and password of a user with a Secure Token. You should see the output:

```bash
profiles: Bootstrap Token escrowed on server: YES
profiles: Bootstrap Token validated.
```

Note: It's recommended to use `sudo profiles validate -type bootstraptoken` instead of `sudo profiles status -type bootstraptoken` because the latter will say the Bootstrap Token is escrowed if it tried to send it, but won't actually verify the server has the token.

**To manually escrow the Bootstrap Token, run:**

```bash
sudo profiles install -type bootstraptoken
```

You'll be prompted for the username and password of a user with a Secure Token. You should see the output:

```
profiles: Create Bootstrap Token created
profiles: Bootstrap Token created
profiles: Bootstrap Token escrowing to server...
profiles: Bootstrap Token escrowed
```

See [this blog post](https://osxbytes.wordpress.com/2019/09/24/about-macos-catalina-bootstrap-token/) for a more in-depth look at Bootstrap Tokens.