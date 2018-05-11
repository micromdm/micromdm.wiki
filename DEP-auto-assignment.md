Starting with v1.3.0 MicroMDM supports DEP auto-assignment.

## Previously

Previously you had to place all of the serial numbers you wanted to assign to a DEP profile into the "devices" key of the DEP profile json file that was then uploaded to MicroMDM to be set on Apple's DEP servers:

```
$ cat /path/to/dep-profile.json
[snip]
  "department": "Engineering",
  "devices": ["C01234ABC567"]
}
$ mdmctl apply dep-profiles -f /path/to/dep-profile.json
Defined DEP Profile with UUID E89A6389E5AAABCD8238072A0C76D3862
```

This workflow continues to work fine. However it means that if you add new devices to the DEP portal for your MDM server you have to manually go back to add the serials to the profile and re-apply it.

## Auto-assignment

Now MicroMDM supports automatically assigning new devices to the DEP profile itself. It does this by matching devices against an auto-assignment filter. Currently only one filter is supported — the `*` filter which matches any and all devices. The way we enable auto-assignment is associating a DEP profile UUID with the auto-assignment filter. By far the easiest way to do this is when you apply the DEP profile itself:

```
$ mdmctl apply dep-profiles -f /path/to/dep-profile.json -filter='*'
Defined DEP Profile with UUID E89A6389E5AAABCD8238072A0C76D3862
Saved auto-assign filter '*' for this DEP profile
```
(*Note:* the `*` is single-quoted in the command to avoid matching files/shell globbing.)

The above is a convenience for taking the DEP Profile UUID that Apple generates to associate with the filter automatically. You could also do this manually, if you wanted:

```
$ mdmctl apply dep-autoassigner -filter='*' -uuid E89A6389E5AAABCD8238072A0C76D3862
saved auto-assign filter '*' to DEP profile UUID 'E89A6389E5AAABCD8238072A0C76D3862'
newly added DEP devices will be auto-assigned to the above profile UUID
```
(*Note:* the default filter is the `*` filter here, unlike above, so you can omit this switch if you like.)

## Listing and working with auto-assigner(s)

You can also list and remove auto-assigners. The typical `get` and `remove` options to `mdmctl` work as expected:

```
$ mdmctl get dep-autoassigners
Filter  DEP Profile UUID
*       E89A6389E5AAABCD8238072A0C76D3862
```

```
$ mdmctl remove dep-autoassigner -filter='*'
removed DEP profile associated with filter '*'
$ mdmctl get dep-autoassigners
Filter  DEP Profile UUID
```
(*Note:* again the default filter is `*`, so you can omit the `-filter` switch if you like.)