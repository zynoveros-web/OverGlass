# OverGlass v4 — Liquid Glass engineering benchmark

## Goal
Upgrade the existing HTML/CSS/JavaScript project with a cohesive iOS 27-inspired liquid glass material. Preserve the toggle, slider and tabs as the only main kit controls. Put experiments, navigation demos and test tools on a separate Debug screen. This is an independent visual study, not an Apple product.

## Role and constraints
Act as a principal graphics engineer, GPU shader specialist and motion designer. Inspect all existing files first. Deliver a self-contained index.html using WebGL 2, no external libraries or network requests, unless the existing project structure requires otherwise. No placeholders, dead controls, fake metrics or TODOs.

State whether you can execute code and open a browser. Use PASS only for tests actually executed and observed; otherwise use FAIL, UNTESTED or SYNTAX-ONLY. Never invent FPS, hardware, scores or results. Report blockers honestly.

## Pipeline
- Shared background texture, half-resolution dual-Kawase blur chain (3–4 levels), and glass composite sampling the actual scene.
- SDF normals, consistent color space and premultiplied alpha. Cap DPR at 2; avoid per-frame allocations and uploads. Handle context loss and restoration.
- Adapt render scale (1, 0.75, 0.5) from rolling p95 frame time; prioritize input responsiveness. Fixed 1/120 s semi-implicit spring integration with bounded catch-up; preserve position and velocity on interruption.

## Material
- Lensing: straight grid lines in the center, curved lines near the rim. Expose refraction and rim width.
- Dispersion: subtle separate RGB sampling near the rim, zero at center.
- Highlights and Fresnel: SDF-gradient normals, movable light, soft shadow, inner edge and specular highlight.
- Frost: Clear-to-Tinted changes both blur and tint. No banding, seams, halos, jaggies, shimmer or clipped highlights.
- Adaptivity: readable text on white, black and busy backgrounds; calculate and display contrast, targeting at least 4.5:1 for normal text.

## Continuous liquid merging
Each droplet retains its own shape, position, velocity and pointer identity. Combine fields with a polynomial smooth-min. The same combined field drives silhouette, normals, refraction, highlights and shadows. A narrow neck forms, thickens, thins and pinches off continuously. Use hysteresis for merge and release, bounded deformation and preserved pointer capture. No brightness jumps, seams, snapping or permanently stuck droplets. Test slow and fast approach, hold and split at several angles.

## Motion and controls
Press squashes along the press axis, stretches with movement and adds localized touch glow. Use spring recovery, bounded momentum and preserved grab offset. Handle pointer cancellation and interruptions from the current visual state.
- Toggle: draggable lens thumb, tap, touch and keyboard.
- Slider: refractive thumb, smooth fill, arrow keys, Home, End, PageUp and PageDown.
- Tabs: sliding glass indicator, selected text and arrow-key navigation.
- Debug demos: interruptible button-to-menu morph, sheet expansion, tab bar shrink and app zoom; restore focus on close.

## Accessibility
Independent Reduce Transparency, Increase Contrast and Reduce Motion settings. Honor system preferences with manual overrides. Use semantic roles, accessible names, visible focus and keyboard operation. Reduced motion preserves state changes without deformation, zoom or overshoot.

## Debug and evidence
Provide working switches for lensing, dispersion, highlights, Fresnel, frost, tint, adaptivity, press, glow, merging, morphing and navigation. Sliders for refraction, rim width, dispersion, blur, tint, light position, merge distance and spring parameters. Grid, white, black, procedural busy background and local image loading. Draggable droplets, movable light, FPS and frame-time graph, reset.
- 30-second merge, drag and navigation benchmarks using real requestAnimationFrame intervals. Report rolling FPS, median and p95 frame time, quality level, resolution, renderer if available, and browser. Copy results JSON.
- Snapshot PNG and labeled frame-strip capture (default 60 frames) for approach/hold/split, press/release, drag, tabs and morph.
- During benchmarks check every rendered frame for luminance and silhouette deltas, neck-width continuity, numeric range and contrast. Debug-only readback; log failing frame indices. Explain measurement limitations.

## Fidelity gate
Score each item 0 (wrong), 1 (close), 2 (correct): lens, rim, depth, liquid continuity, frost, clean pixels, legibility, motion. Review idle, press, drag, merge hold, merge split, slider, tabs, menu morph, sheet and app zoom. Never score unseen frames. If a score is below 2, diagnose the root cause, redesign and re-capture. If the same item fails twice, replace the approach. Log iteration, failure, root cause, change and new scores. Report blockers rather than claiming completion.

## Performance and delivery
Target 60 FPS on a documented reference device; measure 30 seconds per benchmark and report quality and frame times. No unmeasured claims.
1. Environment statement and WORKS / MISSING / REPLACE inspection.
2. Complete runnable code, launch instructions and browser requirements.
3. Effect | test | observed result | status | evidence type.
4. Fidelity item | state | score | frame evidence, plus revision log.
5. Exact remaining tests. Mark untested visual rows UNTESTED; request captures and JSON if browser access is unavailable. Do not call the release complete until all required tests pass.

## Model-specific prompts
Use this shared specification for all models. Keep model version, plan, device, browser, prompt version and evidence with each submission. For Gemini, plan first and then deliver without waiting; for Claude and GPT, inspect and build in the specified stage order. Compare like-for-like results only.
