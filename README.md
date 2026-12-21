<div align="center">

![OverGlass optical study](assets/hero-v2.svg)

# OverGlass

**The liquid glass graphics benchmark**

Material · Motion · Interaction · Performance

[Explore the lab](#glass-laboratory) · [v4 specification](benchmark/liquid-glass-v4.md) · [Leaderboard](#leaderboard) · [VS Code](#use-with-vs-code) · [Contribute](#contribute)

</div>

---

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
