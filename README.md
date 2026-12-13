# SPLTrack: the mobile device app

IMSOARING SPLTrack: For students, instructors and coaches the BGA SPL training card,
the lesson notes from the BGA Instructor Manual, the reference cards and
patter, and each pilots's training record, in one file that works on a
mobile device with no signal.

| File | What it is |
|---|---|
| `index.html` | **The app.** Everything is inside this one file. |
| `manifest.json` | Name, icon and colours for *Add to Home Screen*. |
| `icons/` | The app icons. |

## Putting it on a mobile device

- **Simplest:** send `index.html` to the mobile device, save it, and open it.
- **With a home-screen icon:** host this repository as a static site (for
  example GitHub Pages), open it in Safari or Chrome and choose *Add to Home
  Screen*. Keep `manifest.json` and `icons/` next to `index.html`.

Records are kept in the mobile device's browser. Link the mobile device to your club's server
(Settings → Club sync) so they're shared and backed up.

## Where it's built

This repository holds only the built app. Its source, build scripts, tests,
the club server and the BGA source material are in
[IMsoaringInstruct](https://github.com/ihmpartners/IMsoaringInstruct); the
super-admin console is in
[SPLSuperAdminApp](https://github.com/ihmpartners/SPLSuperAdminApp). To
publish a new build, run `npm run build` in IMsoaringInstruct with this
repository checked out beside it (as `SPLTrackApp`).

## Copyright

The manual, the SPL card and the reference cards are © British Gliding
Association; the card diagrams are by Steve Longland. IMSOARING uses them with
the BGA's permission.
