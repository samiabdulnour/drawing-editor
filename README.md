# Drawing Editor at a github.io address

**https://samiabdulnour.github.io/drawing-editor/** serves [Drawing Editor](https://drawingeditor.com/) as it is,
for networks that block drawingeditor.com (some office networks block new domains). It is a copy: the app itself
is made in [samiabdulnour/render-markup](https://github.com/samiabdulnour/render-markup).

A workflow (`.github/workflows/copy.yml`) looks at render-markup's `main` every 15 minutes, and when it has changed
publishes it here with GitHub Pages, less the `CNAME` file that gives drawingeditor.com its domain. `copied-from`
holds the commit last copied. **Actions › Copy Drawing Editor › Run workflow** copies at once.

Settings, Your name and an installed app are kept per address, so this copy keeps its own.

GitHub turns off a scheduled workflow after 60 days without a commit to the repository. The copy commits
`copied-from` whenever there is a new version, so this only happens after two months with no release. If it does,
**Actions › Copy Drawing Editor › Enable workflow** turns it back on.
