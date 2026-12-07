# Music Manager

Your records, CDs and cassettes, each with an NFC tag. Tap a record on a
reader (or a phone) and its album plays in that room.

## First start

Open **Music Manager** in the sidebar. Choose where your music library is; you can
use more than one:

- **Roon**: enter the address of your Roon Core, then enable "Music Manager" in Roon → Settings → Extensions. Roon zones become rooms.
- **Plex**: sign in on plex.tv and choose the server. Plex players become
  rooms, and Apple TVs and AirPlay speakers can be added as rooms too (the
  App streams the album to them).
- **Music Assistant**: the App finds the Music Assistant App on this machine.
  Create a token in Music Assistant (Settings → Profile → Long-lived tokens)
  and paste it in. Music Assistant's players become rooms.

Sources can be changed later under **Rooms → Music Sources**.

## NFC readers and tags

Scans arrive as Home Assistant tag events, so the Home Assistant companion
app and ESPHome readers work without further setup. A reader can also post
straight to `http://<home assistant>:8487/api/scan`.

## Options

- **Public address**: where phones reach Music Manager, for the links written
  to NFC tags. Leave empty to use this machine's address on port 8487.

## Network

The App uses the host network (Roon, AirPlay and Music Assistant are found on
your LAN) and listens on port 8487. On that port it has no sign-in of its own:
use the sidebar from outside your home.

The live camera (barcode scanning) needs HTTPS: open Music Manager through
Home Assistant's own HTTPS address, or remote access.

## Your own address with HTTPS

To reach Music Manager at an address of your own (for example
`https://music.example.com`, pointing to this machine in your home network):

1. Put the certificate for that name in `/ssl/music-manager/` as `cert.pem`
   (full chain) and `key.pem` (for example with the Samba or SSH app).
2. Set **Public address** to `https://music.example.com` and restart the App.

Music Manager then answers on ports 443 (HTTPS) and 80 (which forwards to
HTTPS); the sidebar keeps working as before. A renewed certificate copied
there is picked up within a minute.

## Moving an existing collection

Copy `music-manager.db` and the `covers` folder from an earlier Music Manager
into `/share/music-manager-import/` and restart the App. The collection is
imported once; what the App had before is kept aside in its data folder.

## iPhone

A Music Manager app for iPhone is coming to the App Store shortly. Until then,
use the Home Assistant companion app or Safari (Share → Add to Home Screen).
