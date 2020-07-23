By default MicroMDM's SCEP server issues certificates with a 1-year expiry. On a macOS MDM enrollment this means that at around 14 days before the [device identity certificate](https://micromdm.io/blog/certificates/) is expired the end-user will get system notifications about an expiring certificate and be guided to renew it.

Unfortunately **Apple has no way to automatically renew** the MDM SCEP certificate. Apple has [some documentation on enabling automatic SCEP profile renewal](https://support.apple.com/en-us/HT204836) but in our testing it explicitly does not work with MDM payloads.

What's worse is that due to the new [UDID-Certificate verification](https://github.com/micromdm/micromdm/issues/358) feature if a user decides to follow the prompts and update their certificate they will **lose the ability to communicate with the MDM server**. This is because MicroMDM will reject their identity certificate on the grounds that it does not match their UDID when they enrolled.

## What, Apple doesn't renew the certificate?

That's right, the device will not automatically renew its certificate when it gets near to its expiration. The best you'll get on macOS is a system notification guiding the user to their certificate expiring.

Apple does have [HT204836](https://support.apple.com/en-us/HT204836) which describes how to turn on auto-renewal for ADCertificate (but not SCEP, MDM, or OTA profile payloads). Indeed, when this switch is turned on, and [MDM debugging is enabled](https://github.com/micromdm/micromdm/wiki/Troubleshooting-MDM#dep--mdm-debug-logging) you will see in the logs:

```
mdmclient: [com.apple.ManagedClient:CertRenewal] [0:MDMDaemon:CertRenewal] Excluding profile from auto renewal because it is an MDM profile (Enrollment Profile (com.github.micromdm.micromdm.enroll: [...]
```

As we can see even with the `AutoRenewCertificatesEnabled` setting turned on, Apple will not renew MDM profiles, making HT204836 useless for our needs.

## And when it does renew, enrollment breaks?

Sort of, but basically yes. MicroMDM employs UDID-Certificate verification. This verification is recommended in the [MDM spec](https://developer.apple.com/business/documentation/MDM-Protocol-Reference.pdf) by Apple, saying:

> An MDM server should identify a connecting device by examining the deviceʼs client identity certificate. The server should then cross-check the UDID reported in the message to ensure that the UDID is associated with the certificate.

Which we do. We do this by associating the device's UDID and certificate _at enrollment time_. But that association is done **only** when a device enrolls, and never after. This means that if a device's identity certificate is updated _outside_ of enrollment (like, by following the expiry prompts that a user gets) then they will have broken their own enrollment. That'll look like this in the MicroMDM logs:

```
Jan 16 18:06:32 micromdm micromdm[20478]: level=info component=udidcertauth msg="device cert hash mismatch" udid=<device UDID>
```

Notably this only appears to happen for DEP or non-OTA manual enrollments. For [OTA enrollments](https://github.com/micromdm/micromdm/wiki/OTA-Enrollment) when an end-user clicks the renewal button an entirely new OTA enrollment happens which, by extension, begins the re-enrollment of MDM as well. I suspect this is because of OTA's separate SCEP step for which the end-user dialog is actually prompting for. In the case of non-OTA and DEP enrollments it's prompting for the MDM profile's SCEP certificate, I think.

## So, what to do?

There's a few options on the table. We've discussed a few them in [issue #557](https://github.com/micromdm/micromdm/issues/557). We'll start with the easiest to manage.

### Re-send the enrollment profile to re-enroll the device.

MDM enrollments support re-sending the enrollment profile to devices as long as a few details in the profile never change. You can't change the permissions to be more permissible, you can't change the enrollment URLs, and you can't change the MDM topic (the Push certificate identity). But if you don't change those attributes you can just send the MDM enrollment profile _over the MDM channel_ to the device and it will re-enroll itself. For MicroMDM this means just exporting the enrollment profile (visiting the enrollment URL `/mdm/enroll`) and sending it again using the API (possibly using the [API tools scripts](https://github.com/micromdm/micromdm/tree/master/tools/api)). Because the device re-enrolls itself it will get a new identity certificate with a new expiration date that is properly associated with its UDID.

While not ideal this appears to be the only Apple-supported pre-emptive, automated (without user interaction) way to renew the device identity certificate.

Apple makes minimal mention of this mechanism in the [MDM spec](https://developer.apple.com/business/documentation/MDM-Protocol-Reference.pdf) in the "Best Practices" section under the "SSL Certificate Trust" header:

> Your MDM server should replace the profile that contains the MDM payload well before any of the certificates in that profile expire.

### Development options

We've also considered a few options in MicroMDM to mitigate this as mentioned in the above GH issue.

* One is to make the UDID-Certificate verification be warning only. This was submitted as [PR #643](https://github.com/micromdm/micromdm/pull/643). The MDM protocol continues to work with an expired device identity certificate (leaving it up to the MDM weather to accept or reject the certificate). MicroMDM does not such check so we could simply allow end-user updates to renew the certificate. But per above end-user would still get the notifications, it's just that they will be able to use the renewal themselves.
* Another option is to try to update the SCEP server to be smart about which UDID is being renewed. Again, because Apple doesn't automatically renew the certificate this still means the end-user is notified and they'll have to click the dialogs themselves.
