# Mobile, Folio & Vitrine

Original three-pair evaluation package for ClawHunt #5191, batch 023/30.

| Sample ID | Original film | Duration | Frames |
|---|---|---:|---:|
| sample_047301 | MOBILE / EQUILIBRIUM — abstract suspended shapes, asymmetric articulated arms, independent swings and visual release | 18s | 432 |
| sample_047331 | FOLIO / SEQUENCE — six independent curved paper leaves, page turns, a six-page editorial gallery and closing volume | 36s | 864 |
| sample_047391 | VITRINE / OBJECTS — original swept ribbon, interlocking open contours and articulated facet sculpture, with dynamic gallery focus and exchange | 62s | 1488 |

Each film is an original kinetic graphic composition rather than a standalone asset turntable. Mobile is an artistic suspension choreography, not mechanical force or balance simulation. Folio geometry is modeled solid paper leaf artwork, not a physical paper simulation. Vitrine objects are stylized floating sculpture studies with graphic risers. No stock or customer assets are used.

## Reproduction and delivery structure
See `meta/metadata.jsonl` for the actual relative project/video paths, format and rendering config. Each `data/sample_ID/project` contains an independently runnable source project; native `scene.blend` preserves named editable 3D mesh objects, materials, orthographic camera, F-curves, typography and packed open fonts. The accompanying `data/sample_ID/video.mp4` uses the same real mesh geometry and per-frame transforms via the exact deterministic software rasterization path. Native Blender Workbench shading and live timing-label metrics vary from video styling; the software renderer is the precise video generation route.

From an individual project directory, install pinned Python dependencies and ensure FFmpeg and Blender 4.3.2 are on PATH. Replace KEY with mobile, folio or vitrine.
```
python render.py KEY --output restored.mp4
python render.py KEY --frame 100 --output frame.png
python qa.py KEY ../video.mp4
blender -b --python-exit-code 1 -P native.py -- KEY rebuilt.blend
blender -b rebuilt.blend --python-exit-code 1 -P reopen.py -- KEY
```
The optimized shared 3D software renderer vectorizes mesh face normal calculation; before use it was checked against the prior non-vectorized implementation on nine actual keyframes of each current artwork. All 27 sampled source frames were pixel-identical. The output was subsequently verified against actual decoded video frames, not a theoretical approximation. See renderer-equivalence.json and VERIFICATION.md, and separate per-project audit evidence. The opening/final storyboard includes actual 2s, 6s and final source frames of each film.

Verify ZIP payload with SHA256SUMS.txt. Fonts are bundled under SIL OFL notices. Full 150-pair production is conditional on sample acceptance, agreed written specs and use-rights terms, delivery schedule and funding.

The additional `folio-gallery-comparison.jpg` shows the fully resolved six-page grid at exactly 27 seconds (video source zero-based frame 648 / native one-based frame 649), after the evolving mid-sequence page turn comparison.
