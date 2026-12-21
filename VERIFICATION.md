# Verification report

Actual saved-file and decoded-video QA for the three independent evaluation pairs. Native scene camera, geometry, packed fonts, object counts and actual animation frame range were inspected after reopening the .blend with Blender 4.3.2 in a separate process. For each object, the original source evaluated transform matrices match the saved, native Blender scene at nine distinct frames before save/reopen and three frames after independent reopen; the video is rendered with the supplied 3D software renderer from the same source geometry and pose definitions. Native Blender mid-scene rendering was inspected separately. It has different Workbench flat lighting and font metrics from the software-generated MP4, so it is not claimed as a pixel-identical video render.

Full H.264 stream decoded with FFmpeg `-xerror` and `ffprobe -count_frames`, not merely container header reads. Actual decoded nine source-index frames compared with lossless software source PNGs, mean absolute RGB error (per channel on 0–255 scale). All adjacent sampled frames are numerically distinct; intended presentation pauses and transitions preserve meaningful material movement in the design. Each packaged source independently executed after splitting its original source module; middle source frame is PNG byte-identical to the original generation source. Separate actual JSON audit results, native preview PNG and packaged-source proof are retained within each project directory.

| Pair | Seconds | Decoded frames | Native mesh motion objects | Max video/source RGB MAE | Max native/source matrix error (9 frames) | Max reopen/source error (3 frames) | Result |
|---|---:|---:|---:|---:|---:|---:|---|
| sample_047301 | 18 | 432 | 19 | 1.5140 | 2.37e-07 | 2.37e-07 | PASS |
| sample_047331 | 36 | 864 | 43 | 0.7853 | 2.32e-07 | 9.81e-08 | PASS |
| sample_047391 | 62 | 1488 | 18 | 1.5360 | 2.37e-07 | 2.37e-07 | PASS |

All videos: 1920×1080, 24/1 fps, H.264 yuv420p MP4; no external dependencies or private assets beyond specified open fonts and installed runtime packages.

All 27 current artwork keyframes matched the original non-vectorized software renderer pixel-identically during pre-render checks; exact optimized video-source implementation is supplied. See renderer-equivalence.json.
