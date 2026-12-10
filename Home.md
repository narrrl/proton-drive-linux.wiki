<!-- Generated from docs/ in the repository by scripts/publish-wiki.sh. Edit the source there; changes made here are overwritten. -->

Proton Drive for Linux is an unofficial Proton Drive client for the Linux desktop. Your Drive
appears as a folder that downloads files when you open them, local folders are backed up and kept
in sync, and a GTK app with a tray icon and a search launcher covers Photos, sharing and more. A
command-line client does all of it from a terminal.

These pages are also published as the
[wiki](https://github.com/narrrl/proton-drive-linux/wiki), generated from the
[`docs/`](https://github.com/narrrl/proton-drive-linux/tree/main/docs) folder of the repository.

## Where to start

- **New here?** [Getting started](Getting-Started) takes you from installing to your first
  synced folder.
- **Installing or updating?** [Installation](Installation) covers Fedora (COPR), Arch (AUR),
  Debian and Ubuntu, NixOS, and building from source.
- **Something not working?** [Troubleshooting](Troubleshooting) starts with `pdfs diagnose`
  and goes through common problems.
- **New computer, or the old one is gone?** [Recovering on a new computer](Recovery) gets your
  synced folders back.
- **Quick question?** Try the [FAQ](FAQ).

## Using it

| Page | What it covers |
|---|---|
| [User guide](User-Guide) | How the pieces fit together, the words the app uses, preferences |
| [Files and offline access](Files-and-Offline) | The `~/ProtonDrive` folder, keeping files available offline, the Trash, earlier versions |
| [Synced folders](Synced-Folders) | Backing up local folders, excluding files, changes waiting to upload, conflicts, pausing |
| [Photos](Photos) | Timeline, albums, places, duplicates, importing from Google Photos |
| [Sharing](Sharing) | Invitations, public links, items shared with you |
| [Computers](Computers) | Other computers in your account, syncing several computers |
| [Search launcher and tray](Launcher-and-Tray) | Finding files from a keyboard shortcut, the tray icon |

## Reference

| Page | What it covers |
|---|---|
| [Command-line reference](Command-Line-Reference) | Every `pdfs` command, grouped by task, and scripting with `--json` |
| [Configuration](Configuration) | `config.json`, environment variables, file locations, the systemd service |
| [Security model](Security-Model) | What protects your files, what is kept on this computer, what the client connects to |
| [Changelog](https://github.com/narrrl/proton-drive-linux/blob/main/docs/CHANGELOG.md) | What changed in each release |

## Contributing

| Page | What it covers |
|---|---|
| [Development guide](Development) | Building, running and debugging from source; common changes; releasing |
| [Architecture](Architecture) | Crates, the local tree, read and write paths, the queue, the sync engine, the control protocol, threads, threat model |
| [Testing](Testing) | Unit tests, simulation runs and the FUSE acceptance suite |
| [Translating](Translating) | Adding and updating translations |
| [Roadmap](Roadmap) | Planned work and verification still owed |
| [Windows](Windows) | The plan for a Windows client on the Cloud Files API, and what is done so far |
| [Bug ledger](https://github.com/narrrl/proton-drive-linux/blob/main/docs/BUGS.md) | Every tracked defect with its analysis and status |

Also see [CONTRIBUTING.md](https://github.com/narrrl/proton-drive-linux/blob/main/CONTRIBUTING.md), and [SECURITY.md](https://github.com/narrrl/proton-drive-linux/blob/main/SECURITY.md) to report a
vulnerability privately.
