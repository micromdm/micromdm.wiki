
# Updating [`CHANGELOG.md`](https://github.com/micromdm/micromdm/blob/main/CHANGELOG.md)

*Choose a new version number, but don't tag it until step #9*

1. Click on the `CHANGELOG.md` "Unreleased" link to get a list of commits and PRs from the existing release to the unreleased version
2. Summarize commits & PRs in markdown and add to the `CHANGELOG.md`
3. Note each contributor for those commits & PRs. Include on line below changes
4. Add release date to the header for this release
5. (Optionally) Add short release title or feature name below version and release date but before list of changes.
6. Update the “...” links in the headers to the previous release to the not-yet-created tag name (i.e. `v1.8.0...main` => `v1.8.0...v1.9.0`)
7. Create new “Unreleased” header for the next release. I.e. `v1.9.0...main`
8. Commit this `CHANGELOG.md`
9. Tag the commit with the new version

# Creating GitHub Release

1. Create release with the same tag name as in step #9 above, making sure to remember to:
2. Upload compiled binary zip to the release
3. Copy the committed summary for inclusion to the release notes
4. Submit the new release! 
