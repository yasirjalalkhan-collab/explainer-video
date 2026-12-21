# Working notes (Doors & Wood experiments)

- Fork: yasirjalalkhan-collab/explainer-video (MIT). Projects live in projects/<name>/index.html,
  workflow .github/workflows/doors-short.yml renders 9:16 1080x1920 with build-film.mjs
  (--no-voice --skip-qa), runner's /usr/bin/google-chrome, apt ffmpeg, pip numpy scipy; output to branch door-out.
- 12 s, 1080x1920, 30 fps took ~20 min total on one runner. Fine for product/explainer shorts, not photoreal.
- Scene API: ExplainerStage(duration,fps,events) + createPhysicalWorld + world.renderToStage, stage.start((t,st)=>...),
  st.drawText / drawMonumentType for registered text; everything must be a pure function of t (seeded rng).
- Door v1 lessons: sine-stripe wood canvas reads as corrugated bars, needs fine low-contrast grain;
  labels with long leaders to fixed side columns cross the whole frame in portrait, keep labels short-hop next
  to each part and show 2-3 at a time; subtitle under the title collided with the frame top.

