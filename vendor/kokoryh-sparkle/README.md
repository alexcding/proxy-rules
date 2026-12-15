# kokoryh/Sparkle — Bilibili scripts (vendored)

Used by [`bilibili_adblock.sgmodule`](../../bilibili_adblock.sgmodule).

- Source: https://github.com/kokoryh/Sparkle/tree/bc123ed3163723ea401cb2f5b2b1b629e9c3e512/dist
- Pinned commit: `bc123ed3163723ea401cb2f5b2b1b629e9c3e512` (2026-12-06)
- Files: `bilibili.protobuf.request.js`, `bilibili.protobuf.response.js`, `bilibili.json.js` — unmodified.
- License: GPL-3.0 (see [`LICENSE`](LICENSE)), © kokoryh.

Vendored so upstream changes don't reach the phone unreviewed. To update: download the same
three files from a newer commit, review the diff (watch for new network calls), update this file.

## Notes from review (2026-12-15)

- Network calls: Bilibili hosts, plus SponsorBlock (`bsb.prts.cc`, request script) and a
  `kokoryh/chronos` zip swap (response script). Both belong to the SponsorBlock/"airborne"
  feature; the module no longer hooks the requests that start it (`View/View` request,
  `DmSegMobile`), and the chronos swap only applies to app builds below 9170000.
- The scripts read `$argument` as a JSON object of named keys. The module used to pass a
  positional list (`[a, b, c, d]`) that never set them, so its settings were removed; the
  script defaults apply (comment cleanup on, uploader list shown, `bsb` on but inert because
  the SponsorBlock request hooks are gone).
