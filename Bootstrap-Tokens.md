macOS devices support a [bootstrap token](https://support.apple.com/zh-sg/guide/deployment/dep24dbdcf9e/web). This page will describe how to work with them.

## Benefits / Things Requiring Bootstrap Tokens

* granting of secure tokens
* Some software updates require a bootstrap token / ScheduleOSUpdate
* Monterey install actions of InstallLater + MaxUserDeferrals shows promise. Also requires Bootstrap Token.
* currently installing a kext profile on M1 also requires bootstrap token.

## Enrollment Profile ServerCapabilities

Need to add `com.apple.mdm.bootstraptoken` to your enrollment profile's `ServerCapabilities`. For new enrollments they'll be BS-enabled.

For existing enrollments you'll either need to re-send the enrollment profile to them (via the MDM channel ideally) or have them walk through the `profiles` workflow.
