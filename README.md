# JanpengKaraoke

Mobile remote control page for the **JanpengKaraoke** Chrome extension.

Open it from the QR code in the extension toolbar, or with a room link:

```
https://gamemysterio.github.io/karaoke-remote/?room=ROOMID
```

It connects directly to the YouTube tab through Trystero (Nostr relays, peer to peer),
using the original remote interface. No server, no account, no analytics service.
Nothing about your plays is sent anywhere except the Issue in this repository that the
extension writes to.

Files:

- `index.html`, `theme.css`, `remote.css`, `remote.js` are the original remote
  interface and logic, with the brand changed to JanpengKaraoke and the stats/guide
  links pointed at this repository. Trystero and its relay list are bundled inside
  `remote.js`, so the page does not depend on a CDN.
- `logo.png` and `record.svg` are the original artwork used by the page.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

Play history is collected as comments on Issue #1 of this repository. The "สถิติ"
link opens that issue, and "คู่มือ" opens the extension README in this repository.
