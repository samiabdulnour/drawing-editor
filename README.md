# Drawing Editor at drawingeditor.com

**https://drawingeditor.com/** is served from here: [Drawing Editor](https://drawingeditor.com/) as it is made in
[samiabdulnour/render-markup](https://github.com/samiabdulnour/render-markup), which serves the same app at
https://samiabdulnour.github.io/render-markup/ for networks that block the domain (some office networks block new
domains).

A workflow (`.github/workflows/copy.yml`) looks at render-markup's `main` every 15 minutes, and when it has changed
publishes it here with GitHub Pages. `copied-from` holds the commit last copied. **Actions › Copy Drawing Editor ›
Run workflow** copies at once.

The domain is set in **Settings › Pages › Custom domain** (with **Enforce HTTPS**): a site published by a workflow
takes it from there, so there is no `CNAME` file. Settings, Your name and an installed app are kept per address, so
drawingeditor.com and the github.io address each keep their own.

GitHub turns off a scheduled workflow after 60 days without a commit to the repository. The copy commits
`copied-from` whenever there is a new version, so this only happens after two months with no release. If it does,
**Actions › Copy Drawing Editor › Enable workflow** turns it back on.
