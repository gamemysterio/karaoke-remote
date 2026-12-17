# JanpengKaraoke

Mobile remote control page for the **JanpengKaraoke** Chrome extension.

Open it from the QR code in the extension toolbar, or with a room link:

```
https://gamemysterio.github.io/karaoke-remote/?room=ROOMID
```

It connects directly to the YouTube tab through Trystero (Nostr relays, peer to peer),
using the original remote interface. No server, no account, no analytics service.
Nothing about your plays is sent anywhere except the `stats.json` file in this repository.

Files:

- `index.html`, `theme.css`, `remote.css`, `remote.js` are the original remote
  interface and logic, with the brand changed to JanpengKaraoke and the stats/guide
  links pointed at this repository. Trystero and its relay list are bundled inside
  `remote.js`, so the page does not depend on a CDN.
- `logo.png` and `record.svg` are the original artwork used by the page.
- `.nojekyll` tells GitHub Pages to serve the files as they are.
- `stats.json` holds the play statistics. The extension reads it and writes it back
  through the GitHub API every time a song plays, so no GitHub Action is needed.
  The "สถิติ" link opens that file, and "คู่มือ" opens the extension README.
- The remote has a slide-out sound panel on the right ("ปรับเสียง"): a volume slider
  and a 5-band equalizer (60 Hz, 230 Hz, 900 Hz, 3.5 kHz, 12 kHz) with Flat / Bass /
  Vocal / Treble presets. Settings are sent to the host computer and applied to the
  actual YouTube audio, so they affect what you hear, not just the remote page.
