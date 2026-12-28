# Character Motion Studio V1.0

A client-side 2D cutout rigging and animation editor.

## Features
- Upload a character image.
- Optional browser-based AI background removal (requires internet and downloads an ML model from IMG.LY CDN).
- Manually cut out body parts with polygon masks.
- Create independent layers for torso, head, arms, forearms, hands, thighs, shins and feet.
- Set a pivot/joint for each part.
- Animate separate parts with Idle, Walk, Run, Wave, Dance and approximate Sit presets.
- Preview, scrub timeline, export PNG and WebM.
- Save and reopen a JSON project.

## Run
Use a modern browser. For background removal and best compatibility, serve over HTTPS (GitHub Pages is suitable) or run a local static server. Open `index.html`.

## Important technical limits
This is a functional 2D cutout rigging tool, not a one-click photorealistic human animator. Body-part segmentation is manual polygon masking. It does not infer anatomical boundaries or reconstruct hidden body areas. Motion presets rotate independent cutout parts around manually placed pivots. Realistic sitting, walking foot contact, facial animation, mesh deformation, IK and MP4 export are not fully implemented. Video export uses WebM via browser MediaRecorder; use a video editor to convert to MP4 if needed.

## Privacy
Image processing and rendering happen locally in the browser. The optional background-removal module/model is fetched from a third-party CDN only when activated. No image upload backend is included.
