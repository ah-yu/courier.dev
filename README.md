# Courier

English · [简体中文](README.zh-CN.md)

Sync your Obsidian vault across devices — end-to-end encrypted, in real time.

![Courier syncing a note between two devices](packages/plugin/assets/sync-demo.gif)

Courier is an open-source sync solution for Obsidian: a plugin for desktop and mobile, a headless
CLI for machines that never open Obsidian, and one server that you run yourself.

## What Courier does

- **End-to-end encrypted.** Note contents and paths are encrypted with a key derived from your vault
  password before they leave the device. The server stores the ciphertext, sizes and timestamps, plus
  the account name, vault name and device labels you choose; it never sees your password or your
  notes.
- **Changes arrive as you type.** Edits on one device reach the others in real time, so the same
  note converges everywhere without a manual sync step.
- **Every device, one engine.** The Obsidian plugin runs on desktop and mobile, and `courier-cli`
  runs the same sync engine on a NAS or VPS — it keeps syncing while Obsidian is closed.
- **History you can go back to.** Every file keeps a version chain: browse its versions, restore an
  old one, or recover a deleted note from the recycle bin for as long as your server's retention
  keeps it.
- **Conflicts are parked, not merged.** When a conflict happens there is no implicit merge: the
  remote version wins and the local one is parked beside it as
  `note-2026-10-31-120000.conflict.md`; compare the two and replace in one click.
- **You choose what syncs.** Markdown and Canvas always sync. Other file types, excluded folders
  and Obsidian's config folder are configured per device and per vault.

## Requirements

- Obsidian 1.13.0 or newer.

## Getting started

Install the plugin or deploy the server by following the guides on the
[Courier website](https://couriersync.dev/).

## Privacy and network use

- **Network use.** The plugin contacts only the server address you enter (and Obsidian's own
  community-plugin update check). It sends encrypted file content, encrypted paths, sizes,
  timestamps and the device label you set. There is no telemetry, no analytics and no crash
  reporting, and no third-party service is contacted.
- **What the server can see.** Its operator can see the account and vault names you chose, which
  vaults exist, their sizes, version timestamps and device labels — not your notes, paths or
  passwords.
- **Credentials on the device.** The user key and plugin settings live in the plugin's `data.json`
  inside the vault; the derived vault key is kept in Obsidian's device-local storage and does not
  enter the vault, so vault-level syncing (iCloud, Dropbox, Git) cannot carry it off the device.

## Support

- Getting the [Courier desktop app](https://couriersync.dev/) is the most direct way to support
  Courier's development.
- If Courier is useful to you, star the repository and share it — both help other people find the
  project.

## Documentation

- [Documentation index](docs/README.md) — sync engine rules, scope, plugin, server, API, CLI and
  the release process.

## License

[Apache License 2.0](LICENSE)
