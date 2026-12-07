# Music Manager for Home Assistant

Your records, CDs and cassettes, each with an NFC tag. Tap a record on a reader
or with your phone, and its album plays in that room from **Roon**, **Plex**
or **Music Assistant**, including Apple TVs and AirPlay speakers.

![Music Manager in Home Assistant: the collection as a shelf](images/desktop-shelf.jpg)

- **Your collection on a shelf.** Browse by cover or spine, filter vinyl, CD and
  cassette, search by artist, title, label or catalogue number.
- **Add a record in seconds.** Photograph the barcode, or the catalogue number on
  the spine. Details and cover come from MusicBrainz and Discogs.
- **Linked to your library.** Each record is matched to the album in Roon, Plex
  or Music Assistant. Confirm the match, or choose another album.
- **Tap to play.** NFC readers (ESPHome) and phones play the album in their
  room. Tap again to pause.
- **Inside Home Assistant.** Music Manager sits in the sidebar, behind Home
  Assistant's sign-in, and works with remote access.

| | |
|---|---|
| ![A record linked to its album in Roon and Plex](images/desktop-record.jpg) | ![Adding a record by barcode or catalogue number](images/desktop-add.jpg) |

<p>
  <img src="images/phone-collection.jpg" alt="Music Manager on a phone" width="260">
  &nbsp;
  <img src="images/phone-record.jpg" alt="A record on a phone" width="260">
</p>

**iPhone app:** Music Manager for iPhone is coming to the App Store shortly.

## Install

[![Add this repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ftechioio%2Fhome-assistant-apps)

Or add it by hand:

1. In Home Assistant, open **Settings → Apps → App store**.
2. Open the **⋮** menu (top right) → **Repositories**, paste
   `https://github.com/techioio/home-assistant-apps` and choose **Add**.
3. Find **Music Manager** in the store, choose **Install**, then **Start**.
   Turn on **Show in sidebar**.
4. Open **Music Manager** in the sidebar. The first screen asks where your music
   is: Roon, Plex, Music Assistant, or more than one.

Updates appear in Home Assistant like any other app update.

### Requirements

- Home Assistant OS (or a Supervised installation) on a 64-bit machine:
  Raspberry Pi 4 or 5, Home Assistant Green or Yellow, or an Intel/AMD computer.
- At least one of: a Roon Core, a Plex Media Server with a music library,
  or Music Assistant.
- For NFC: NTAG215 or similar tags, and a reader (ESPHome with a PN532) or a
  phone with NFC.

### Setting up your music

- **Roon:** enter your Roon Core's address, then enable *Music Manager*
  (by techioio) in Roon → Settings → Extensions. Roon zones become rooms.
- **Plex:** sign in with your Plex account and choose the server. Plex players
  become rooms; Apple TVs and AirPlay speakers can be added as rooms too.
- **Music Assistant:** Music Manager finds Music Assistant on the same machine.
  Create a long-lived token in Music Assistant (Settings → Profile) and paste
  it in. Music Assistant's players become rooms.

More in the app's **Documentation** tab in Home Assistant, including your own
address with HTTPS (for camera scanning on phones) and NFC readers.

## License

Free for personal, non-commercial use. See [LICENSE](LICENSE).

## Support

Questions and problems: [open an issue](https://github.com/techioio/home-assistant-apps/issues).
