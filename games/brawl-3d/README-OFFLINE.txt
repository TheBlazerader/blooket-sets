BRAWL 3D — MOSTLY OFFLINE PACKAGE

Contents
- index.html: launcher with the jsDelivr base URL removed
- Build/: Unity loader, framework, and all supplied WASM/data chunks
- Images/logo.png and style.css
- sw.js: same-origin offline cache
- StreamingAssets/: placeholder only; no StreamingAssets files were present in the supplied ZIP

SETUP
1. Upload the contents of this folder together to an HTTPS static host, such as your GitHub Pages repository.
2. Open index.html online once and let the game finish loading completely.
3. Reopen the same hosted page while online once more if needed to let the browser cache the full build.
4. After the browser has cached the game assets, try reopening the page offline.

IMPORTANT
- Do not open index.html using file://. Unity WebGL fetches the split build files, and service workers require HTTPS (or localhost).
- Browser storage quotas and cache eviction vary. Offline availability is not guaranteed if the browser clears site data or evicts the cache.
- Yandex SDK/cloud saves, ads, leaderboards, payments, and Yandex Metrica are not available offline. The game is configured to start without the Yandex SDK; local game saving depends on the game's own implementation.
- The original ZIP did not include StreamingAssets. If a level or feature requests a missing file from that folder, that file must be downloaded separately.
- This is an offline-friendly static package, not a verified standalone desktop build.
