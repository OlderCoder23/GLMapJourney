markdown
# Project Rules: Grand Lake 3D Historical GPS Tour
- **Stack:** Vanilla HTML5, CSS3, ES6 JavaScript + Three.js (loaded via ES module CDN) + Web Geolocation API. Zero npm build steps or bundlers.
- **Target Devices:** iPadOS and iOS Mobile Safari, plus Android Chrome, packaged as a Progressive Web App (`manifest.json` + service worker).
- **Performance Budget:** Keep total scene geometry under 50k triangles and avoid heavy post-processing so Mobile Safari never hits WebGL memory limits.
- **Modular Architecture (Token Saver):** Keep data in `/src/data/stops.js`, audio in `/src/audioPlayer.js`, and each historical cutscene in its own small file inside `/src/scenes/`. Never rewrite existing modules unless explicitly asked.
- **GPS & iPad Testing:** Use `navigator.geolocation.watchPosition` with `enableHighAccuracy: true` to convert real-world lat/lon coordinates into local Three.js X/Z meters relative to `TOWN_ANCHOR`. Always include an on-screen "Simulate Walk" toggle with a virtual D-pad/joystick so the tour can be tested indoors on an iPad.
- **iOS Audio & MP3 Rules:** Always import `tourAudio` from `/src/audioPlayer.js
