## mdmctl
_Primary tool used for interacting with MicroMDM_

| sub-command       | description |
| -------------     | ------------- |
| get               | Display one or many resources  |
| apply             | Apply a Blueprint  |
| config            | Display or set configuration  |
| remove            | Remove a resource  |
| mdmcert           | Create new MDM Push Certificate  |
| mdmcert.download  | Request new MDM Push Certificate from https://mdmcert.download  |
| version           | Display mdmctl version  |


***

### get
_Display one or many resources_

| sub-command       | description |
| -------------     | ------------- |
#### devices
```
USAGE
  mdmctl get devices [flags]

FLAGS
  -serials   comma seperated list of serials to search
```

* blueprints
* dep-tokens
* dep-devices
* dep-account
* dep-profiles
* dep-autoassigners
* users
* profiles
* apps
