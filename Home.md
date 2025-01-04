- [3rd-party clients](#3rd-party-clients)
  - [Known apps which use the Notes API](#known-apps-which-use-the-notes-api)
  - [Known apps which integrate with the Notes app without using the Notes API](#known-apps-which-integrate-with-the-notes-app-without-using-the-notes-api)
  - [Others](#others)
- [3rd-party developer documentation](#3rd-party-developer-documentation)

# 3rd-party clients

Since the Notes app stores all contents as casual `.md` or `.txt` files, 3rd party apps don't need to interact with the Notes API directly. You can use any editor of your choice to manage your notes and synchronize them with the default [Nextcloud client](https://nextcloud.com/install/#install-clients) or using [`WebDAV`](https://docs.nextcloud.com/server/20/user_manual/en/files/access_webdav.html).
The Notes API provides a interface that focuses on the contents of the Notes app and allows an easy and backward compatible access to your notes.

## Known apps which use the Notes API

### Android

- [Nextcloud Notes](https://github.com/stefan-niedermann/nextcloud-notes)
  - [Google Play](https://play.google.com/store/apps/details?id=it.niedermann.owncloud.notes)
  - [F-Droid](https://f-droid.org/repository/browse/?fdid=it.niedermann.owncloud.notes)

### iOS

- [CloudNotes](https://github.com/owncloud/notes-iOS-App)
  - [iTunes](https://itunes.apple.com/us/app/cloudnotes-owncloud-notes/id813973264?ls=1&mt=8)

### Linux desktop and mobile

- [Iotas](https://gitlab.gnome.org/World/iotas)
  - [Flathub](https://flathub.org/apps/org.gnome.gitlab.cheywood.Iotas)

### OS X

- [CloudNotes](https://github.com/owncloud/notes-OSX-App)
  - [Binaries](http://peterandlinda.com/download/CloudNotes.zip) 
- [Nextcloud Notes Client](https://github.com/dgmid/nextcloud-notes-mac-client)
  - [Binaries](https://github.com/dgmid/nextcloud-notes-mac-client/releases/tag/v1.4.4)

### Sailfish OS

- [Nextcloud notes client](https://github.com/scharel/harbour-nextcloudnotes)
  - [OpenRepos](https://openrepos.net/content/scharel/nextcloud-notes)

### Alexa skill

- [Nextcloud Notes Alexa Skill](https://github.com/mathiasconradt/nextcloud-notes-alexa-skill) (currently not maintained)

### Others
- [NextCloud Notes Command Line Interface](https://git.danielmoch.com/nncli/about) (currently not maintained)

## Known apps which integrate with the Notes app without using the Notes API

### Android

- [MyOwnNotes](https://github.com/aykit/MyOwnNotes) (currently not maintained)
  - [Google Play](https://play.google.com/store/apps/details?id=org.aykit.MyOwnNotes)
  - [F-Droid](https://f-droid.org/repository/browse/?fdid=org.aykit.MyOwnNotes)

### Windows, Linux & OS X

- [QOwnNotes](https://www.qownnotes.org/)
  - [Installation manual](https://www.qownnotes.org/installation/)

## Others

### Google Keep export

- [gkeep_to_nextcloud_notes](https://github.com/matthoug/gkeep_to_nextcloud_notes): Python script to export notes from Google Keep as text files in a format which is compatible with the Notes app

### Clipper extension

- [note](https://github.com/einalex/note): Script that turns selected text into a text file which is compatible with the Notes app

### CLI client

- [notes](https://github.com/nereusx/notes): Command line tool to manage note files which are compatible with the Notes app


# 3rd-party Developer Documentation

Documentation for people who want to integrate their apps with Nextcloud Notes

* [REST API documentation](https://github.com/nextcloud/notes/blob/master/docs/api/README.md)