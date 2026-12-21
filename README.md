<div align="center">

![OverGlass — Liquid Glass AI Benchmark](assets/hero-v2.svg)

# ◈ OverGlass

**A graphics lab for the next generation of glass interfaces.**

[Open the interactive dashboard](index.html) · [Enable GitHub Pages](https://github.com/zynoveros-web/OverGlass/settings/pages)

`GRAPHICS LAB` · `AI BENCHMARK` · `OVEROS`

[![GitHub stars](https://img.shields.io/github/stars/zynoveros-web/OverGlass?style=for-the-badge&color=6478ff)](https://github.com/zynoveros-web/OverGlass/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/zynoveros-web/OverGlass?style=for-the-badge&color=8b5cf6)](https://github.com/zynoveros-web/OverGlass/forks)
[![GitHub issues](https://img.shields.io/github/issues/zynoveros-web/OverGlass?style=for-the-badge&color=06b6d4)](https://github.com/zynoveros-web/OverGlass/issues)

[Explore](#-the-vision) · [Quick start](#-quick-start) · [Glass lab](#-glass-laboratory) · [Leaderboard](#-ai-leaderboard) · [Prompt](#-official-benchmark-prompt) · [Roadmap](#-roadmap) · [Contribute](#-contribute)

</div>

---

## ◇ The vision

OverGlass is an experimental project exploring how well AI can create beautiful, functional Liquid Glass interfaces. The goal is to compare implementations using the same prompt and a consistent evaluation rubric.

From frosted surfaces to responsive refraction, the focus is on both visual quality and real interaction.

## ◇ Quick start

1. Open the [official prompt](benchmark/prompt.txt) and choose a target platform.
2. Run the same prompt with each AI under comparable conditions.
3. Evaluate the runnable output using the [100-point rubric](#-benchmark).
4. Submit evidence and results through an [issue](https://github.com/zynoveros-web/OverGlass/issues/new).

## ✦ Glass laboratory

![Material, motion and verification workflow](assets/lab-panels.svg)

| Feature | What we're exploring |
| --- | --- |
| Refraction | Lens-like distortion and light bending |
| Dispersion | Subtle chromatic edges |
| Fresnel | Angle-inspired edge highlights |
| Frost | Adjustable blur, grain and tint |
| Adaptive contrast | Readable light and dark surfaces |
| Motion | Press, merge and morph transitions |
| Performance | Smooth rendering and measured frame rates |
| Accessibility | Reduced motion and readable controls |

## ◎ Benchmark

<details>
<summary><strong>Scoring rubric · 100 points</strong></summary>

Each AI receives the same prompt. Evaluate the actual working result, not just a screenshot.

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

Record the model, prompt, browser, device and test conditions alongside every score. Clearly distinguish measured results from subjective ratings.


---

## 🏆 AI leaderboard

The [interactive dashboard](index.html) includes animated cards and free/paid plan views. Paid results are not yet established.

![Illustrated preliminary free-plan ranking](assets/leaderboard.svg)

### Free plan · Preliminary ranking

<sub>Community starting ranking · Free plans · Not a verified benchmark</sub>

| Rank | AI | Plan |
| --- | --- | --- |
| 🥇 1 | Claude | Free |
| 🥈 2 | GPT (ChatGPT) | Free |
| 🥉 3 | Gemini | Free |

> **Ranking warning:** This is a preliminary subjective ranking, not a measured or independently verified result. Results depend on the model, prompt, usage limits, platform and test conditions. Paid plans may perform better or offer access to different models and tools; the ranking may change. No paid-plan ranking has been established.

## ◈ Official benchmark prompt

<details>
<summary><strong>▸ Open the full benchmark prompt</strong></summary>

[Open the standalone prompt](benchmark/prompt.txt) · [Download source](https://raw.githubusercontent.com/zynoveros-web/OverGlass/main/benchmark/prompt.txt)

Copy the prompt below into each AI. Replace [platform] with the same target platform for every test. Keep the prompt and test conditions identical.

```text
ROLE
Principal graphics engineer and motion designer. Build an iOS 27-style Liquid Glass UI in [platform]

PROCESS
1. Inspect the project and list your plan.
2. Build the material, then motion, then components.
3. Keep a checklist of every effect. Don't advance until the current one passes.

EFFECTS AND PASS TESTS
- Lensing: grid lines bend at the rim, stay straight in the center.
- Dispersion: faint color split at the rim only.
- Highlights and Fresnel: move correctly with the light.
- Frost and tint: the Clear-to-Tinted slider visibly changes both.
- Adaptivity: text stays readable over white, black and busy photos.
- Press: squash, stretch, touch glow and springy recovery.
- Merge: two dragged shapes join and split like droplets.
- Morph: buttons expand into menus without jumping.
- Controls: slider and toggle thumbs become lenses while dragged.
- Navigation: tab bar shrinks, sheets expand, apps zoom open and closed, all interruptible.
- Accessibility: Reduce Transparency, Increase Contrast and Reduce Motion work.

RULES
Real GPU shader. No placeholders, dead buttons, fake effects or TODOs. 60fps, measured with an on-screen FPS counter.

DELIVERY
Complete runnable code, a debug screen to toggle each effect, and a final pass/fail table. Mark anything you couldn't test as untested, never as passed.
```

</details>

## ◎ Results and verification

| AI | Free plan rank | Score / 100 | Test status |
| --- | ---: | --- | --- |
| Claude | 1 | 100 | tested |
| GPT (ChatGPT) | 2 | 85 | tested |
| Gemini | 3 | — | Untested |

The scores and test labels above are project-reported and have not been independently verified. The ranking is a starting opinion, not evidence of a controlled benchmark. Record exact model versions, date, platform, hardware, FPS measurements and pass/fail results before assigning scores. Paid plans must be tested separately.

### Effect checklist

- [ ] Lensing and dispersion
- [ ] Highlights and Fresnel
- [ ] Frost, tint and adaptivity
- [ ] Press, merge and morph
- [ ] Controls and navigation
- [ ] Accessibility settings
- [ ] GPU shader and measured FPS
- [ ] Runnable code and debug screen


## ◇ Roadmap

<details>
<summary><strong>Project milestones</strong></summary>

- [ ] Publish the shared benchmark prompt
- [ ] Build an interactive glass playground
- [ ] Add adjustable glass parameters and live preview
- [ ] Export runnable source code
- [ ] Build a comparison leaderboard
- [ ] Publish reproducible performance tests
- [ ] Collect community submissions

</details>

## ✦ Contribute

Have a glass implementation or benchmark result? Open an [issue](https://github.com/zynoveros-web/OverGlass/issues) with your model, prompt, source code and test results.

### Submission template

<details>
<summary><strong>Copy the benchmark report template</strong></summary>

```text
Model and version:
Plan (free / paid):
Test date:
Target platform:
Device / GPU / browser:
Prompt version:
Source code or demo:
Measured FPS and test duration:
Effect pass / fail / untested:
Score and scoring notes:
Known limitations:
```

</details>

## ◈ Project status

### Run the dashboard

Open `index.html` using a local web server (for example, VS Code Live Server) to load the prompt and use the copy button. To publish it, enable GitHub Pages in repository Settings → Pages and select the main branch and root folder. The dashboard is a static site; it does not collect or verify results automatically.

<details>
<summary><strong>Current release status</strong></summary>

OverGlass is in its early planning stage. The benchmark prompt, rubric and project artwork are available in this repository. The interactive playground, code export and automated testing are planned, not completed releases.

</details>

---

<div align="center">

**◈ OverGlass** · An OverOS project

*Build. Compare. Refine.*

[Report a result](https://github.com/zynoveros-web/OverGlass/issues/new) · [View commits](https://github.com/zynoveros-web/OverGlass/commits/main/) · [Star the project](https://github.com/zynoveros-web/OverGlass/stargazers)

[Back to top](#-overglass)

</div>
