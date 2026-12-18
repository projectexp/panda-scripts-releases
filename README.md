# Releases repository (auto-publish)

This folder is the template for your **public** GitHub repo that the launcher reads from,
e.g. `your-github-name/panda-scripts-releases`. It only holds compiled jars. Never put source code here.

```
plugins/          drop plugin jars here
clients/          client jars (e.g. reasonps.jar)
launcher/         PandaLauncher.jar (new launcher versions)
panda.json        names, descriptions, categories, external clients, Discord link, announcement
tools/            panda-issuer.jar (used by the Action; contains no private keys)
.github/workflows/publish.yml
```

## One-time setup

1. Create the repo on GitHub and upload everything in this folder (including the hidden `.github` folder).
2. Repo **Settings > Secrets and variables > Actions > New repository secret**
   - Name: `RELEASE_KEY`
   - Value: open `keys/release_private.key` in Notepad and paste its contents.
3. Repo **Settings > Actions > General > Workflow permissions**: choose **Read and write permissions**.
4. Set `githubOwner` and `githubRepo` in the launcher's `Config.java` to this repo and rebuild the launcher.

## Publishing (this is all you do from now on)

Commit or upload jars into `plugins/` (or `clients/`, `launcher/`) and push.
On GitHub's website you can just drag and drop files into the folder and click **Commit changes**.

The Action then, within about a minute:
- hashes every jar and rebuilds `manifest.json`,
- signs it with your release key,
- adds an entry to `changelog.json` that lists what changed, using your **commit message** as the title.
  Lines after the first line of the commit message become the notes.

Every launcher sees it on its next check (every 10 minutes by default):
- **changed jars** update automatically, even if you didn't change the version,
- **new jars** install automatically for users whose license includes them,
- **What's New** shows the changelog entry.

## Naming

- The **file name is the plugin id**: `plugins/bandos-prayer.jar` has the id `bandos-prayer`.
  Use that same id in licenses (`--plugins bandos-prayer`) and in `PandaLicense.require("bandos-prayer")`.
- A version in the file name is picked up: `bandos-prayer-1.3.0.jar` is id `bandos-prayer`, version `1.3.0`.
  Without one, the version is the commit date (`2026.12.18.1532`). Either way, any change to the jar triggers an update.
- When you rename `bandos-prayer-1.3.0.jar` to `bandos-prayer-1.4.0.jar`, delete the old file in the same commit.
- Deleting a jar removes the plugin from the launcher's list (installed copies stay until the user removes them).

Jars must be under 100 MB (GitHub's file limit).
