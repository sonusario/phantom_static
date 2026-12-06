# Phantom Static

**Live:** https://sonusario.github.io/phantom_static/

Hide a picture in moving noise. Every frame is static on its own; the image only appears in how frames relate over time, which your eye adds up and a paused frame can't show. Use the demo scene, a video, a still or animated image (GIF, animated WebP/PNG), or your camera, stack two form layers into hybrids, filter the source (banding, threshold, dither, quadtree, closed-region fill, colour harmonies), try two-eye modes (depth, lustre, colour that only both eyes fused can see, and animated magic-eye autostereograms for parallel or cross-eyed viewing), tune the gamut budget, run attacks that try to recover the picture from still frames, and export to WebM, MP4, AVI or a ZIP of PNG frames.

Everything runs in the browser. It installs as a progressive web app and works offline once loaded.

Files: `index.html` (the whole app), `sw.js` (offline cache), `manifest.webmanifest` and icons.
