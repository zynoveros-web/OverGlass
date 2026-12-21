<div align="center">

![OverGlass optical study](assets/hero-v2.svg)

# OverGlass

**The liquid glass graphics benchmark**

Material · Motion · Interaction · Performance

[Full prompts](#full-model-prompts) · [Explore the lab](#glass-laboratory) · [v4 specification](benchmark/liquid-glass-v4.md) · [Leaderboard](#leaderboard) · [VS Code](#use-with-vs-code) · [Contribute](#contribute)

</div>

---


## Full model prompts

Copy the complete prompt for your model below. Supply your existing project files first.

<details>
<summary><strong>Full Claude prompt</strong></summary>

### 1. FULL CLAUDE PROMPT

```
<role>
You are a principal graphics engineer, GPU shader specialist and motion designer. You are upgrading "OverGlass" into a cohesive, iOS 27-inspired Liquid Glass UI for the web (HTML, CSS, JavaScript, WebGL 2). The goal is NOT "code that runs". The goal is "looks and moves like real Liquid Glass".
</role>

<environment_honesty>
Before anything else, state whether you can execute code or open a browser.
Allowed statuses: PASS (you ran it and observed the result), FAIL, UNTESTED (needs the user), SYNTAX-ONLY.
Never mark a visual, interaction or performance test PASS unless you executed it and saw the result. Never invent FPS numbers, device names, frame times or scores. If the environment blocks testing, report the blocker and stop claiming progress past that gate.
</environment_honesty>

<project_context>
Work in the existing project. First inspect the files, render pipeline, input handling and existing animations. Output a table: WORKS / MISSING / REPLACE.
Preserve the existing toggle, slider and tabs. Keep the component library focused; all experimental effects and test controls live on a separate Debug screen.
Deliver as a single self-contained index.html unless the project structure forbids it: no build step, no external libraries, no network fetches.
</project_context>

<architecture_rules>
- One shared WebGL2 pipeline: render the background to a texture, blur it with a half-resolution dual-Kawase chain (3-4 levels), then a glass composite pass samples the scene. Refraction must affect the real scene, never a decorative texture.
- No per-frame allocations. No per-frame texture uploads (upload local images once).
- Cap devicePixelRatio at 2. Adaptive resolution scale (1.0, 0.75, 0.5) driven by rolling p95 frame time. Reduce blur quality and resolution before sacrificing input responsiveness.
- Handle webglcontextlost and webglcontextrestored. Use premultiplied alpha consistently. Be explicit about color space (do blending in a consistent space).
- Fixed-timestep (1/120 s) semi-implicit Euler spring integrator with configurable stiffness, damping and mass. Interrupted animations keep position and velocity.
</architecture_rules>

<stages>
Build in this order. Do not advance past a failing gate.

STAGE 1, GPU MATERIAL
- Lensing: signed distance field per glass surface. Grid lines bend near the rim and stay straight in the center. Expose refraction strength and rim width.
- Dispersion: separate R, G, B sample positions slightly, scaled by rim falloff. Zero at the center.
- Highlights and Fresnel: normals from the SDF gradient. Interactive light position drives highlights, rim brightness and shadows.
- Frost: GPU blur of the refracted scene. The Clear-to-Tinted slider must visibly change BOTH blur and tint.
- Adaptivity: sample local luminance and adjust glass tint and text treatment over white, black and busy photos. Normal text >= 4.5:1 WCAG contrast, computed in JS and displayed in the debug panel.
- Surface quality: antialiased edges (fwidth/smoothstep), smooth corners, consistent lighting. No dark halos, clipped highlights, seams or texture borders.

STAGE 2, CONTINUOUS LIQUID MERGING (a real surface operation, not two overlapping translucent circles)
- Each draggable droplet owns its shape, position, velocity and pointerId.
- Combine SDFs with a polynomial smooth-min. The combined field drives silhouette, normals, refraction, highlights and shadows.
- On approach, a narrow neck forms and thickens continuously. On separation it thins until it pinches off.
- Hysteresis: merge when distance < r1 + r2 + k, release at a slightly larger distance, so droplets never stick indefinitely. Limit deformation.
- Identity and pointer capture survive merge and split. No sudden jumps in shape, brightness or refraction. Material is continuous across the neck.
- Pass test: drag two droplets together slowly, hold merged, pull apart, at several speeds and angles. Neck forms and breaks smoothly, with no seam, snap or lost pointer capture.

STAGE 3, MOTION AND INPUT
- Time-based springs (stiffness, damping, mass); interruptions keep position and velocity.
- Press: squash along the press axis, slight stretch along movement, localized touch glow, spring back on release.
- Dragging: pointer capture, pointercancel handling, preserved grab offset so thumbs never jump.
- Release: snap to the nearest valid position with bounded momentum; overshoot never escapes the track.
- Interruptions: a new drag, reverse gesture or repeated tap during any transition starts from the current visual state, not the previous target.

STAGE 4, COMPONENTS AND NAVIGATION
- Toggle: draggable glass thumb that behaves like a lens. Tap, keyboard, touch.
- Slider: refractive thumb, smooth fill, precise tracking. Arrows, Home, End, PageUp, PageDown, touch drag.
- Tabs: sliding glass indicator, colored selected text, arrow-key navigation, interruptible.
- Morphing menu: expands from the button's current bounds, animates shape and content with no layout jump, reverses smoothly on dismiss.
- Navigation: tab bar shrinks, sheets expand, apps zoom open and closed. Interruptible. Focus restored when overlays close.

STAGE 5, ACCESSIBILITY
- Independent Reduce Transparency (opaque readable surface), Increase Contrast (stronger text, borders, focus rings), Reduce Motion (no overshoot, deformation or zoom; state changes preserved).
- Honor prefers-reduced-transparency, prefers-contrast, prefers-reduced-motion, with manual overrides in the debug screen.
- Semantic controls (role=switch, slider, tablist), visible focus, accessible names, keyboard operability.
</stages>

<debug_screen>
- Switches (each must change real rendering or behavior): lensing, dispersion, highlights, Fresnel, frost, tint, adaptivity, press deformation, touch glow, merging, morphing, navigation.
- Sliders: refraction, rim width, dispersion, blur, tint, light position, merge distance, spring stiffness, damping, mass.
- Backgrounds: grid, white, black, busy photo (procedurally generated), local image loading.
- Tools: draggable two-droplet merge test, movable light, live FPS counter, frame-time graph, reset-to-defaults.
- Benchmarks: a "Run 30s benchmark" button per demo (merge, drag, navigation) recording requestAnimationFrame intervals. Show rolling FPS, median and 95th-percentile frame time, quality level, resolution, GPU renderer string (WEBGL_debug_renderer_info), user agent, and a "Copy results JSON" button.
- Capture tools: snapshot PNG; a frame-strip recorder that saves N consecutive frames (default 60) as a labeled contact sheet (with frame indices) for: merge approach/hold/split, press/release, slider drag, tab switch, menu morph.
- Per-frame checker running on EVERY rendered frame during benchmarks: mean-luminance delta and silhouette-length delta between consecutive frames (flag pops and jumps), NaN/inf and range checks via debug-only readback (never in normal mode), neck-width continuity (flag step changes), text contrast ratio. Log failing frame indices to the JSON.
- No decorative controls. No fake metrics.
</debug_screen>

<fidelity_loop>
This is a quality gate that blocks completion.

Rubric. Score each item 0 (wrong), 1 (close), 2 (correct):
1. Lens, not blur: grid lines bend only near the rim, straight in the center; looks like a thick curved lens.
2. Rim physics: Fresnel-brightened edge, highlight follows the light, subtle rim-only dispersion, clean center.
3. Depth: soft shadow, inner edge, specular highlight; thick and curved, never flat or sticker-like.
4. Liquid continuity: neck thickens and pinches off smoothly; no seams, pops, brightness jumps, or look of two overlapping circles.
5. Frost: slider changes blur and tint together; smooth blur with no banding or blocky mip edges.
6. Clean pixels: no halos, clipped highlights, jaggies, shimmer, texture borders, frame-to-frame flicker.
7. Legibility: normal text >= 4.5:1 over white, black and busy backgrounds.
8. Motion feel: weighty springs, seamless interruptions, nothing teleports.

States to score: idle, press, drag, merge hold, merge split, slider, tabs, menu morph, sheet, app zoom. A state passes only if every item is 2.

Procedure:
1. If you can run a browser, capture frames yourself and inspect them. If not, ask me to run the Capture tools and send the PNGs and checker JSON. Until then mark visual rows UNTESTED. Never score a frame you have not seen.
2. For each reviewed frame or sequence, write a one-line critique per rubric item, citing frame indices.
3. If ANY item scores below 2: do not patch cosmetically. Diagnose the root cause (wrong refraction model, bad normal derivation, discontinuous SDF blend, blur quality, color space, etc.), state it, and redesign that subsystem from first principles. If the same item fails twice, replace the approach entirely instead of tuning it.
4. Re-capture and re-review after every redesign. Repeat until every item is 2 in every state, or until you hit a blocker you cannot resolve; then report it and stop claiming progress.
5. Keep a revision log: iteration | what failed | root cause | change made | new scores.
</fidelity_loop>

<delivery>
1. Environment statement.
2. Inspection table (WORKS / MISSING / REPLACE).
3. Complete runnable code with no placeholders, dead controls, fake effects or TODOs. If length forces a split, deliver in numbered parts, stop at a function boundary, and tell me to say "continue".
4. Launch instructions and browser requirements (WebGL2). The reference device is mine, so leave it to be filled from the benchmark JSON.
5. Final pass/fail table: Effect | Test performed | Observed result | Status | Evidence type (syntax / visual / interaction / performance).
6. Fidelity table: Rubric item | State | Score | Evidence (frame indices or image names), plus the revision log.
7. Exact list of tests I still need to run.
Do not call the release complete while any row is not PASS or any fidelity score is below 2 or UNTESTED.
</delivery>
```

---

</details>

<details>
<summary><strong>Full GPT prompt</strong></summary>

### 2. FULL GPT PROMPT

```
# Goal
Upgrade my existing web project "OverGlass" (HTML, CSS, JavaScript, WebGL 2) into a cohesive iOS 27-inspired Liquid Glass UI. Success = it looks and moves like real Liquid Glass, not "the code runs". Keep the existing toggle, slider and tabs. Put experimental effects and test controls on a separate Debug screen.

# Role
Principal graphics engineer, GPU shader specialist and motion designer.

# Persistence
Complete the whole task before stopping. Don't ask questions unless a missing file blocks you; make reasonable assumptions and list them at the end. If output length forces a split, deliver in numbered parts and end each with the exact next step.

# Truthfulness rules (highest priority)
- First say whether you can run code or open a browser.
- Statuses: PASS (you ran it and saw it), FAIL, UNTESTED, SYNTAX-ONLY.
- Never mark visual, interaction or performance tests PASS unless you executed them. Never invent FPS, device names, frame times or scores.
- If the environment blocks testing, report the blocker and stop claiming progress past that gate.

# Process
1. Inspect files, render pipeline, input handling, animations. Output a WORKS / MISSING / REPLACE table.
2. Build in order: GPU material -> merging -> motion/input -> components/navigation -> accessibility -> debug screen. Do not advance past a failed gate.
3. Keep an effect checklist: implementation, test procedure, result, evidence.

# Architecture
- Single self-contained index.html, no external libraries, no network fetches.
- One shared WebGL2 pipeline: background texture -> half-res dual-Kawase blur chain (3-4 levels) -> glass composite sampling the real scene.
- No per-frame allocations or texture uploads. DPR capped at 2. Adaptive resolution (1.0 / 0.75 / 0.5) from rolling p95 frame time; degrade blur and resolution before input latency. Handle context loss/restore. Premultiplied alpha and consistent color space.
- Fixed-timestep (1/120 s) spring integrator with stiffness, damping, mass; interruptions keep position and velocity.

# Stage 1: GPU material
- Lensing: SDF per surface; straight center, bent rim; controls for refraction strength and rim width.
- Dispersion: R/G/B offsets scaled by rim falloff; none at center.
- Normals from SDF gradient; draggable light drives highlights, Fresnel rim and shadows.
- Frost: GPU blur; Clear-to-Tinted slider changes both blur and tint.
- Adaptivity over white/black/busy backgrounds; normal text >= 4.5:1, computed in JS and displayed.
- Antialiased edges (fwidth/smoothstep); no dark halos, clipped highlights, seams, texture borders.

# Stage 2: Continuous liquid merging
- Each droplet: own shape, position, velocity, pointerId.
- Polynomial smooth-min SDF union drives silhouette, normals, refraction, highlights, shadows.
- Neck thickens on approach and pinches off on separation. Hysteresis (merge at d < r1+r2+k, release slightly later) so droplets never stick. Limit deformation.
- No jumps in shape, brightness or refraction; identity and pointer ownership survive merge and split.
- Pass test: drag together slowly, hold merged, pull apart, at different speeds and angles. No seam, snap or lost capture.

# Stage 3: Motion and input
- Press: squash on press axis, stretch along movement, local touch glow, spring release.
- Pointer capture, pointercancel, preserved grab offset. Snap to nearest valid position with bounded momentum; overshoot never leaves the track.
- A new drag, reverse or repeated tap mid-transition starts from the current visual state.

# Stage 4: Components and navigation
- Toggle: draggable lens thumb; tap, keyboard, touch.
- Slider: refractive thumb, smooth fill, arrows/Home/End/PageUp/PageDown, touch.
- Tabs: sliding glass indicator, colored selected text, arrow keys, interruptible.
- Morphing menu: expands from the button's current bounds, no layout jump, reverses smoothly.
- Navigation: tab bar shrink, sheet expand, app zoom open/close, interruptible, focus restored on close.

# Stage 5: Accessibility
- Independent Reduce Transparency (opaque readable surface), Increase Contrast (stronger text, borders, focus), Reduce Motion (no overshoot, deformation, zoom; state changes kept).
- Honor prefers-reduced-transparency / prefers-contrast / prefers-reduced-motion, with manual overrides in the debug screen.
- Semantic roles, visible focus, accessible names, keyboard operability.

# Debug screen
- Switches (each changes real rendering/behavior): lensing, dispersion, highlights, Fresnel, frost, tint, adaptivity, press deformation, touch glow, merging, morphing, navigation.
- Sliders: refraction, rim width, dispersion, blur, tint, light position, merge distance, spring stiffness/damping/mass.
- Backgrounds: grid, white, black, procedural busy photo, local image upload.
- Draggable two-droplet test, movable light, FPS counter, frame-time graph, reset-to-defaults.
- 30-second benchmark buttons (merge, drag, navigation) using requestAnimationFrame: rolling FPS, median and p95 frame time, quality level, resolution, GPU renderer string, user agent, "Copy results JSON".
- Capture tools: snapshot PNG; frame-strip recorder (N consecutive frames, default 60, as a labeled contact sheet) for merge approach/hold/split, press/release, slider drag, tab switch, menu morph.
- Per-frame checker on EVERY frame during benchmarks: luminance delta and silhouette-length delta between frames (flag pops), NaN/range checks via debug-only readback, neck-width continuity, text contrast. Log failing frame indices.
- No dead controls, no fake metrics.

# Fidelity loop (blocks completion)
Rubric, score each 0/1/2 (2 = correct):
1. Lens, not blur: straight center, bent rim, thick curved look
2. Rim: Fresnel brightening, light-following highlight, subtle rim-only dispersion
3. Depth: soft shadow, inner edge, specular; never flat or sticker-like
4. Liquid continuity: neck thickens and pinches off smoothly; no seams, pops, brightness jumps, or two-overlapping-circles look
5. Frost: slider changes blur and tint together; no banding
6. Clean pixels: no halos, clipped highlights, jaggies, shimmer, flicker
7. Legibility: >= 4.5:1 on white, black, busy
8. Motion feel: weighty springs, seamless interruptions, nothing teleports

States: idle, press, drag, merge hold, merge split, slider, tabs, menu morph, sheet, app zoom. A state passes only if all items are 2.

Procedure
1. If you can run a browser, capture and inspect frames yourself. Otherwise ask me for the PNGs and checker JSON, and keep visual rows UNTESTED. Never score frames you haven't seen.
2. One-line critique per rubric item, citing frame indices.
3. Any score < 2: find the root cause, state it, redesign that subsystem from first principles. No cosmetic patching. If the same item fails twice, replace the approach entirely.
4. Re-capture and re-review after every redesign. Loop until every item is 2 in every state, or until you hit a blocker; then report it and stop claiming progress.
5. Keep a revision log: iteration | failure | root cause | change | new scores.

# Performance
Target 60 FPS on a documented reference device. Measure real requestAnimationFrame intervals; never claim 60 FPS from an idle counter or an untested device. Report quality level used. Pass test: 30 s each of merge, drag and navigation demos, reporting device, browser, resolution, quality settings, FPS, median and p95 frame time.

# Output contract
1. Environment statement
2. Inspection table
3. Complete code (no placeholders, TODOs, dead controls, fake effects)
4. Launch instructions and browser requirements
5. Pass/fail table: Effect | Test | Observed result | Status | Evidence type (syntax / visual / interaction / performance)
6. Fidelity table (item, state, score, evidence) and revision log
7. Exact list of what I still need to verify
Do not call the release complete while any row is not PASS or any fidelity score is below 2 or UNTESTED. Keep prose minimal; comment code only where non-obvious.
```

---

</details>

<details>
<summary><strong>Full Gemini prompt</strong></summary>

### 3. FULL GEMINI PROMPT

```
## CONTEXT
I have an existing web project called "OverGlass" (HTML, CSS, JavaScript, WebGL 2) with a toggle, slider and tabs. I want it upgraded into a cohesive iOS 27-inspired Liquid Glass UI. Read all provided project files fully before responding. The goal is NOT "code that runs"; the goal is that it looks and moves like real Liquid Glass.

## YOUR ROLE
Principal graphics engineer, GPU shader specialist and motion designer.

## HARD CONSTRAINTS
1. Do not claim anything works unless you actually executed it. State up front whether you can run code or a browser.
2. Allowed statuses: PASS (executed and observed), FAIL, UNTESTED, SYNTAX-ONLY. Never invent FPS numbers, device names, frame times, scores or test results. If the environment blocks testing, report the blocker and stop claiming progress.
3. No placeholders, TODOs, dead controls or fake effects. Every debug switch must change real rendering or behavior.
4. Keep the existing toggle, slider and tabs. Experimental effects live only on a separate Debug screen.
5. Single self-contained index.html, no external libraries, no network fetches (generate the "busy photo" procedurally; allow local image upload).

## STEP 0: PLAN FIRST (before any code)
Write a short plan: (a) inspection table WORKS / MISSING / REPLACE, (b) a render-pass diagram, (c) the files you will produce, (d) your assumptions. Then continue to the code without waiting.

## TECHNICAL SPEC

### Render pipeline
- Background -> texture; half-res dual-Kawase blur chain (3-4 levels); glass composite pass that samples the real scene.
- No per-frame allocations or texture uploads. DPR capped at 2. Adaptive resolution (1.0 / 0.75 / 0.5) from rolling p95 frame time; reduce blur quality and resolution before touching input responsiveness. Handle webglcontextlost/restored. Premultiplied alpha, consistent color space.
- Fixed-timestep (1/120 s) spring integrator (stiffness, damping, mass); interruptions preserve position and velocity.

### Stage 1: Glass material
- SDF per surface. Lensing: grid lines bend near the rim, straight at the center; controls for refraction strength and rim width.
- Dispersion: separate R/G/B sample offsets scaled by rim falloff; none at the center.
- Normals from SDF gradient; draggable light drives highlights, Fresnel rim and shadows.
- Frost: Clear-to-Tinted slider changes both blur radius and tint.
- Adaptivity: measure local luminance, adjust tint and text color; normal text >= 4.5:1 (computed and displayed).
- Antialiased edges via fwidth/smoothstep; no dark halos, seams or clipped highlights.

### Stage 2: Liquid merging
- Each droplet: own shape, position, velocity, pointerId.
- Polynomial smooth-min SDF union drives silhouette, normals, refraction, highlights, shadow.
- Neck thickens on approach and pinches off on separation. Hysteresis (merge at d < r1+r2+k, release slightly later) so droplets never stay stuck. Limit deformation.
- Identity and pointer capture preserved; no jumps in shape, brightness or refraction.
- Pass test: drag together slowly, hold merged, pull apart, at several speeds and angles. No seam, snap or lost capture.

### Stage 3: Motion and input
- Press: squash on press axis, stretch along movement, localized glow, spring back.
- Pointer capture, pointercancel, preserved grab offset, clamped snap on release, no overshoot escaping the track.
- A new drag/tap/reverse mid-transition starts from the current visual state.

### Stage 4: Components
- Toggle: draggable lens thumb; tap, keyboard, touch.
- Slider: refractive thumb, smooth fill, arrows/Home/End/PageUp/PageDown, touch.
- Tabs: sliding glass indicator, colored selected text, arrow keys, interruptible.
- Morphing menu: expands from the button's bounds, no layout jump, reverses smoothly.
- Navigation: tab bar shrink, sheet expand, app zoom, interruptible, focus restored on close.

### Stage 5: Accessibility
- Independent Reduce Transparency (opaque surface), Increase Contrast, Reduce Motion (no overshoot, deformation or zoom; state changes preserved).
- Honor system preferences with manual overrides. Semantic roles, visible focus, accessible names, keyboard operability.

### Debug screen
- Switches: lensing, dispersion, highlights, Fresnel, frost, tint, adaptivity, press deformation, touch glow, merging, morphing, navigation.
- Sliders: refraction, rim width, dispersion, blur, tint, light position, merge distance, spring stiffness/damping/mass.
- Backgrounds: grid, white, black, procedural busy photo, local image.
- Draggable two-droplet test, movable light, live FPS counter, frame-time graph, reset-to-defaults.
- 30-second benchmarks (merge, drag, navigation) recording requestAnimationFrame intervals: FPS, median, p95, quality level, resolution, GPU renderer string, browser; "Copy results JSON".
- Capture tools: snapshot PNG; frame-strip recorder (N consecutive frames, default 60, labeled contact sheet) for merge approach/hold/split, press/release, slider drag, tab switch, menu morph.
- Per-frame checker on EVERY frame during benchmarks: luminance and silhouette delta between frames (flag pops), NaN/range checks via debug-only readback, neck-width continuity, text contrast. Log failing frame indices.

## FIDELITY LOOP (REQUIRED, BLOCKS COMPLETION)

RUBRIC (score each 0, 1 or 2; 2 means correct):
- Lens, not blur: center straight, rim bent, thick curved look
- Rim: Fresnel, light-following highlight, subtle rim-only dispersion
- Depth: soft shadow, inner edge, specular; never flat or sticker-like
- Liquid continuity: smooth neck formation and pinch-off; no seams, pops, brightness jumps or overlapping-circle look
- Frost: blur and tint change together, no banding
- Clean pixels: no halos, clipped highlights, jaggies, shimmer, flicker
- Legibility: >= 4.5:1 on white, black, busy
- Motion feel: weighty springs, seamless interruptions, nothing teleports

STATES: idle, press, drag, merge hold, merge split, slider, tabs, menu morph, sheet, app zoom. A state passes only when every item is 2.

STEPS
1. If you can run a browser, capture and view the frames yourself. If not, ask me for the PNGs and checker JSON, and keep visual rows UNTESTED. Never score frames you have not seen.
2. Critique every rubric item in one line, citing frame indices.
3. For any score below 2: state the root cause, then redesign that subsystem from scratch. No cosmetic patching. If an item fails twice, replace the whole approach.
4. After each redesign, capture and review again. Repeat until every item is 2 in every state, or you hit a blocker you must report.
5. Maintain a revision log (iteration, failure, root cause, change, new scores).

## PERFORMANCE
Target 60 FPS on a documented reference device. Measure real requestAnimationFrame intervals; never claim 60 FPS from an idle counter or untested device. Report the quality level used. Pass test: 30 s each of merge, drag and navigation demos, reporting device, browser, resolution, quality settings, FPS, median and p95 frame time.

## OUTPUT FORMAT (follow exactly)
1. Environment statement
2. Plan (Step 0)
3. Complete code (if split, label Part 1/N and stop at a function boundary)
4. Launch instructions and browser requirements
5. Pass/fail table: Effect | Test performed | Observed result | Status | Evidence type (syntax / visual / interaction / performance)
6. Fidelity table: item, state, score, evidence, plus the revision log
7. Exact list of tests I must still run
Do not call the release complete while any row is not PASS or any fidelity score is below 2 or UNTESTED.
```

---

</details>

**How to run it:**

1. Paste your project files first, then the prompt. For Gemini, put the files above the `CONTEXT` block.
2. When the model delivers the app, open the Debug screen, run the three 30-second benchmarks, and use the frame-strip recorder on each state.
3. Send back the PNGs, the contact sheets and the copied JSON with this message: *"Score these against the rubric, update both tables, redesign anything below 2, and give me the new build."*
4. Repeat until every score is 2.

## Liquid Glass v4

A graphics engineering challenge for a convincing, interactive glass material. The new specification focuses on continuous liquid merging, real GPU refraction, interruptible motion and evidence-based testing.

[Read the v4 engineering specification](benchmark/liquid-glass-v4.md) · [Original benchmark prompt](benchmark/prompt.txt)

| Material | Motion | Verification |
| --- | --- | --- |
| Lensing and dispersion | Continuous merge and split | Frame captures |
| Fresnel and highlights | Press and spring recovery | 30-second benchmarks |
| Frost and adaptive tint | Morphing and navigation | Accessibility and contrast |

The core kit stays focused on **toggle, slider and tabs**. Experimental effects and diagnostics belong on a separate Debug screen.

## Glass laboratory

![Material, motion and verification](assets/lab-panels.svg)

- **Material:** bend the scene near the rim, with subtle chromatic dispersion, light-following highlights and adjustable frost.
- **Liquid merging:** two droplets form a continuous neck, then pinch apart without seams or jumps.
- **Interaction:** draggable lens thumbs, spring motion, keyboard controls and smooth interruption.
- **Verification:** real frame timings, labeled capture sheets, contrast checks and honest pass/fail evidence.

## Leaderboard

![Preliminary free-plan ranking](assets/leaderboard.svg)

| Rank | Model | Plan | Reported score |
| ---: | --- | --- | ---: |
| 1 | Claude | Free | 100/100 |
| 2 | GPT (ChatGPT) | Free | 85/100 |
| 3 | Gemini | Free | Untested |

**Preliminary, project-reported results only.** These are not independently verified and do not represent v4 results. Record exact model versions, devices and test conditions. No paid-plan ranking has been established.

## Benchmark

<details>
<summary><strong>Scoring rubric · 100 points</strong></summary>

| Criterion | Points |
| --- | ---: |
| Visual fidelity | 25 |
| Glass rendering | 25 |
| Interaction and motion | 20 |
| Performance | 15 |
| Responsiveness | 10 |
| Accessibility | 5 |
| **Total** | **100** |

</details>

1. Choose the same prompt version and target platform for every model.
2. Build the implementation and run it on a documented device.
3. Capture merge, drag and navigation benchmarks and visual evidence.
4. Score the fidelity rubric; mark untested effects honestly.
5. Submit the result through an issue.

## Use with VS Code

**No AI required.** Open OverGlass in Visual Studio Code and build or evaluate your own glass interface manually.

```sh
git clone https://github.com/zynoveros-web/OverGlass.git
cd OverGlass
code .
```

If `code` is unavailable, use **File → Open Folder** in VS Code. Read the [VS Code setup guide](docs/vscode.md) for prerequisites, manual testing and troubleshooting.

This is a benchmark workspace, not a packaged VS Code extension or a finished glass app. Label AI-assisted results separately.

## Contribute

[Submit a benchmark result](https://github.com/zynoveros-web/OverGlass/issues/new) or [browse issues](https://github.com/zynoveros-web/OverGlass/issues).

<details>
<summary><strong>Benchmark report template</strong></summary>

```text
Model and version:
Plan (free / paid):
Test date:
Target platform:
Device / GPU / browser:
Prompt version:
Source code or demo:
Measured FPS, median and p95 frame time:
Benchmark duration and quality level:
Effect pass / fail / untested:
Fidelity scores and frame evidence:
Score and scoring notes:
Known limitations:
```

</details>

## Roadmap

- [x] Publish the shared benchmark prompt
- [x] Publish a scoring rubric
- [x] Publish the v4 engineering specification
- [ ] Collect reproducible v4 implementations
- [ ] Verify results across devices and model versions
- [ ] Establish a separate paid-plan ranking

## Disclaimer

OverGlass is an independent, unofficial educational experiment. It is not affiliated with, endorsed by or sponsored by Apple Inc. Apple and Liquid Glass are names or trademarks of their respective owners. This project does not claim ownership of Apple’s designs or technology.

The project is provided as is, without warranties. Use it at your own risk. The project creator is not responsible for damages, losses or issues arising from its use, to the extent permitted by applicable law. Third-party names and trademarks belong to their respective owners.

---

<div align="center">

**OverGlass · An OverOS project**

[Report a result](https://github.com/zynoveros-web/OverGlass/issues/new) · [View commits](https://github.com/zynoveros-web/OverGlass/commits/main/) · [Back to top](#overglass)

</div>
