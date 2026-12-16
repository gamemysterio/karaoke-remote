# Karaoke Remote

Mobile remote control page for the **Karaoke-Youtube (My Version)** Chrome extension.

Open it from the QR code in the extension toolbar, or with a room link:

```
https://gamemysterio.github.io/karaoke-remote/?room=ROOMID
```

It connects directly to the YouTube tab through Trystero (Nostr relays, peer to peer).
No server, no account, no analytics service. Nothing about your plays is sent anywhere
except the Issue in this repository that the extension writes to.

Files:

- `index.html` is the whole remote UI.
- `vendor/trystero-nostr-0.27.0.js` is the bundled Trystero Nostr build, the same
  version and relay list that the extension uses. Keeping it in the repo means the
  page does not depend on a CDN.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

Play history is collected as comments on Issue #1 of this repository.
