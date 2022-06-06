You can use MicroMDM Blueprints to automatically deploy [Munki](https://github.com/munki/munki) when a device enrolls. You can follow these steps to add Munki deployment to an existing Blueprint:

* Download desired munkitools pkg.
  * For Munki versions below 5.7, use the -DEP version of the pkg
* Sign the package and generate the manifest
  * `mdmctl apply app -pkg munkitools-5.7.0.4429.pkg -pkg-url "https://munki.example.com/repo/bootstrap/munkitools-5.7.0.4429_signed.pkg" -sign-identity /path/to/signing_cert.p12 -out munkitools-5.7.0.4429_signed.pkg -manifest munkitools-5.7.0.4429.plist`
    * -pkg should be a local path the downloaded unsigned pkg
    * -pkg-url will be the location where you will upload the signed pkg
    * -sign-identity should be a local path your Apple "Developer ID Installer" .p12 file
    * -out will be the local path where the signed pkg will be output
    * -manfiest will be the local path where the manifest will be output
* Put the signed pkg and manifest on a webserver somewhere
  * It might be useful to create a `bootstrap` folder in your Munki repo adjacent to the catalogs, pkgs, etc folders and put these files there. This way you can use your existing Munki web server to serve the files.
  * The manifest includes the URL you specified with `-pkg-url` above, so make sure that the signed pkg is actually available at that URL.
  * Add the manifest to your bootstrap.json:
```json
    "install_application_manifest_urls": [
        "https://munki.example.com/repo/bootstrap/munkitools-5.7.0.4429.plist"
    ],
```
* Reapply the blueprint:
  * `mdmctl apply blueprints -f blueprint.json`
