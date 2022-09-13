Update: the issue [#546](https://github.com/micromdm/micromdm/issues/546) referenced in the following text was marked as [completed](https://github.com/micromdm/micromdm/issues?q=is%3Aissue+is%3Aclosed+archived%3Afalse+reason%3Acompleted) in https://github.com/micromdm/micromdm/pull/633 [on 6 Jan 2020](https://github.com/micromdm/micromdm/issues/546#event-2925622958). 

The following text's purpose is to document the process before that fix, in case you run a very outdated version of MicroMDM.

There is no need to follow this if you are on version 1.7.1 or higher.

Due to issue [#546](https://github.com/micromdm/micromdm/issues/546), MicroMDM is able to store as many DEP tokens as possible BUT only uses the first loaded, even if expired.

DEP tokens expire after a year, so they must be rotated at least once a year. Additionally, if the account used to create the DEP token has its password reset, the token will be invalidated. See [here](https://grahamrpugh.com/2019/12/20/asm-abm-appleid-password-change-causes-bad-times.html) for more details.

## Updating and Downloading the new DEP Token

1. Log in to either [Apple School Manager](https://school.apple.com) or [Apple Business Manager](https://business.apple.com)
2. Browse to your MicroMDM server under MDM Servers.
3. Download your updated token.

## Removing Previous and Uploading a new DEP Token

1. Log in to a terminal session of your MicroMDM server (SSH, Google Cloud Shell, DigitalOcean "Access Console", etc).
2. Download [BoltBrowser](https://github.com/br0xen/boltbrowser) for your OS.
3. Stop the MicroMDM service.
4. **Make a backup of your MicroMDM Database!** `cp /var/db/micromdm/micromdm.db /var/db/micromdm/micromdm_Backup.db`
5. Access the DB with BoltBrowser: `/path/to/boltbrowser /var/db/micromdm/micromdm.db`
6. Press down until you highlight the mdm.DEPToken table.
7. On the CK Keys, press SHIFT+D to delete all of the CK entries.
8. Press `q` or `ESC` to exit BoltBrowser.
9. Start the MicroMDM service.
10. Using `mdmctl`, upload the new DEP Token: `/path/to/mdmctl apply dep-tokens -import /path/to/new/token.p7m`

_In some cases you may need to restart the MicroMDM service after uploading a new DEP Token_

11. Stop the MicroMDM service, then Start the MicroMDM service.
 