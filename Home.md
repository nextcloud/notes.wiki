- [3rd-party clients](#3rd-party-clients)
  - [Known apps which use the Notes API](#known-apps-which-use-the-notes-api)
  - [Known apps which integrate with the Notes app without using the Notes API](#known-apps-which-integrate-with-the-notes-app-without-using-the-notes-api)
  - [Others](#others)
- [3rd-party developer documentation](#3rd-party-developer-documentation)

# 3rd-party clients

Since the Notes app stores all contents as casual `.md` or `.txt` files, 3rd party apps don't need to interact with the Notes API directly. You can use any editor of your choice to manage your notes and synchronize them with the default [Nextcloud client](https://nextcloud.com/install/#install-clients) or using [`WebDAV`](https://docs.nextcloud.com/server/latest/user_manual/en/files/access_webdav.html).
The Notes API provides an interface that focuses on the contents of the Notes app and allows an easy and backward compatible access to your notes.

## Known apps which use the Notes API

### Android

- [Nextcloud Notes](https://github.com/nextcloud/notes-android)
  - [Google Play](https://play.google.com/store/apps/details?id=it.niedermann.owncloud.notes)
  - [F-Droid](https://f-droid.org/packages/it.niedermann.owncloud.notes/)
- [Quillpad](https://github.com/quillpad/quillpad) (Nextcloud sync is experimental)
  - [Google Play](https://play.google.com/store/apps/details?id=io.github.quillpad)
  - [F-Droid](https://f-droid.org/packages/io.github.quillpad/)
- [QOwnNotes Android](https://github.com/qownnotes/qownnotes-android)

### iOS

- [Nextcloud Notes](https://github.com/nextcloud/notes-ios)
  - [App Store](https://apps.apple.com/app/nextcloud-notes/id813973264)

### Linux desktop and mobile

- [Iotas](https://gitlab.gnome.org/World/iotas)
  - [Flathub](https://flathub.org/apps/org.gnome.World.Iotas)

### OS X

- [Nextcloud Notes Client](https://github.com/dgmid/nextcloud-notes-mac-client) (no updates since 2021)
  - [Binaries](https://github.com/dgmid/nextcloud-notes-mac-client/releases/latest)

### Sailfish OS

- [Nextcloud notes client](https://github.com/scharel/harbour-nextcloudnotes) (no updates since 2023)
  - [OpenRepos](https://openrepos.net/content/scharel/nextcloud-notes)

### AI assistants

- [Nextcloud MCP Server](https://github.com/cbcoutinho/nextcloud-mcp-server): MCP server that gives AI assistants access to Nextcloud, including notes

## Known apps which integrate with the Notes app without using the Notes API

### Windows, Linux & OS X

- [QOwnNotes](https://www.qownnotes.org/)
  - [Installation manual](https://www.qownnotes.org/installation/)

## Others

### Google Keep export

- [gkeep_to_nextcloud_notes](https://github.com/matthoug/gkeep_to_nextcloud_notes): Python script to export notes from Google Keep as text files in a format which is compatible with the Notes app

# 3rd-party Developer Documentation

Documentation for people who want to integrate their apps with Nextcloud Notes

* [REST API documentation](https://github.com/nextcloud/notes/blob/main/docs/api/README.md)
