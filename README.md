# Feelwell

**Name it. Face it. Move on.**

Feelwell is a free, interactive feelings wheel. Tap to find the word for what you feel, then pick a healthy next step. It works in your phone's browser and can be added to your mobile device's home screen like any other app. Nothing to download, no account needed.

**Open it:** https://mightywaters.github.io/feelwell/
**Share / install page:** https://mightywaters.github.io/feelwell/install.html

## Files

- `index.html`: the app
- `install.html`: the page people land on from a shared link, with home-screen steps
- `manifest.json`, `sw.js`: make it installable and usable offline
- `og-image.jpg`: the picture shown when the link is shared
- `dict/`: the offline dictionary (WordNet, Princeton University) used when someone edits a word on the wheel; keep this folder as it is
- `icon-*.png`, `apple-touch-icon-180.png`, `favicon-32.png`: app icons

Keep the app files together in the top level of the repository, and keep the `dict` folder alongside them.

## Credits

Dictionary meanings come from WordNet 3.0, © 2006 Princeton University (https://wordnet.princeton.edu/license-and-commercial-use). The license text is in `dict/WORDNET-LICENSE.txt`.
