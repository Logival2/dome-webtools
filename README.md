# Webtools · experimentation

Research tools for an immersive audiovisual piece. Everything runs in the browser.
Online: https://logival2.github.io/dome-webtools/ (the home page lists the versions).

## Versions

- **V1 · Spectral travel** (`tools_spectre_000/`): the spectrogram of a sound becomes a 3D space. Time is depth, and the camera moves forward as the sound plays. Each frequency becomes particles that light up, close in and burst with the sound; anomalies standing out from the background are framed and measured.
  - Opens with a short intro (place and date typed on black); `?intro=0` or `?t=42` skip it.
  - Space play/pause · ←/→ seek 5 s · H hide panel · P export PNG · R record WebM (with sound)
  - Drop any sound file on the image to analyse it (mono, stereo, 5.0, 5.1…).

- **V2 · Gaussian splats** (`tools_gausian_000/`): a viewer for 3D gaussian splatting `.ply` (INRIA format) and `.spz` files, drawn as splats (with view-dependent colour) or as a point cloud that can hide transparent or oversized gaussians (floaters).
  - The scene stays dark: bursts of noise leave a source on the ground and spread as spherical waves. The space shows only where a wave passes, then fades out like an echo.
  - Drag to look · W A S D / arrows move · Q E down / up · Shift faster · wheel forward / back · Space pulse · B place the source · F overview · 0 origin · P export PNG · H hide panel
  - The default splat is `data/export.spz` (48 MB, published): the original `export.ply` (463 MB) compressed with Spark's `transcodeSpz`, every gaussian and full view-dependent colour kept. The `.ply` stays out of git; if `export.spz` is missing the tool falls back to `data/export.ply`. Drop any `.ply` or `.spz` on the image.

- **V3 · Spectral travel 001** (`tools_spectre_001/`): a new version of V1. The camera no longer travels along the spectrogram: you stand still at the centre while the music plays, and the spectrum of the current instant moves around you in 3D, each channel coming from its speaker's direction (5.0, 5.1, stereo…). *Memory* keeps the last seconds, moving away like a wave. Shapes: dome, wall, floor, hybrid. No typed intro.
- **V4 · Gaussian splats 001** (`tools_gausian_001/`): the forest seen through its sound. The 5.0 recording of Spectral travel (`audio/`) plays; what stands out from the background noise (a call, a cry) sends waves of light through the forest from a point around the listening point, in the direction it comes from (lows near the ground, highs in the canopy). Long calls send wave after wave; between them, many small sparks. The scene stays dark except where a wave passes. Dots mark the sources for now.
  - Space play / pause · drop a `.ply`, a `.spz` or a sound file on the image · same moves as V2
  - Same default splat as V2 (`data/export.spz`).

## Run locally

Browsers block reading the default sound from `file://`. Two options:
- open the tool folder with a local server (e.g. VS Code Live Server);
- or open the page directly and drop the sound file on the image.

Each tool carries its own `ui/` and `fonts/`, so it opens from any server root.
