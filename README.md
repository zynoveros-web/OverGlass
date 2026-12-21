<div align="center">

![OverGlass optical study](assets/hero-v2.svg)

# OverGlass

**An independent AI graphics benchmark**

Material · Motion · Interaction · Performance

[Benchmark](#benchmark) · [Leaderboard](#leaderboard) · [Prompt](benchmark/prompt.txt) · [VS Code](#use-with-vs-code) · [Contribute](#contribute)

</div>

---

## The vision

OverGlass explores how different AI models build glass interfaces. The challenge is not simply to draw a translucent panel: it is to deliver a working material with convincing light, responsive motion and accessible controls.

The same prompt and scoring rubric should be used for every model. Screenshots alone are not enough.

## Glass laboratory

![Material, motion and verification](assets/lab-panels.svg)

| Study | What to evaluate |
| --- | --- |
| Material | Lensing, dispersion, Fresnel, frost and tint |
| Motion | Press, merge, morph and interruptible navigation |
| Verification | Frame rate, accessibility and pass/fail evidence |

## Leaderboard

![Preliminary free-plan ranking](assets/leaderboard.svg)

| Rank | Model | Plan | Reported score |
| ---: | --- | --- | ---: |
| 1 | Claude | Free | 100/100 |
| 2 | GPT (ChatGPT) | Free | 85/100 |
| 3 | Gemini | Free | Untested |

**Important:** These are preliminary project-reported results, not independently verified measurements. Exact model versions and test conditions matter. Paid plans may differ; no paid-plan ranking has been established.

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

1. Open the [official benchmark prompt](benchmark/prompt.txt).
2. Choose the same target platform and prompt for every model.
3. Run the generated implementation and record evidence.
4. Score against the rubric; mark untested effects honestly.
5. Submit the results through an issue.

## Use with VS Code

**No AI required.** Open OverGlass in Visual Studio Code and build or evaluate your own glass interface manually. The prompt, rubric and artwork are available as ordinary project files.

```sh
git clone https://github.com/zynoveros-web/OverGlass.git
cd OverGlass
code .
```

If `code` is unavailable, use **File → Open Folder** in VS Code. Read the [complete VS Code setup guide](docs/vscode.md) for prerequisites, manual testing and troubleshooting.

This is a local benchmark workspace, not a packaged VS Code extension or a finished glass app. You can write your own implementation without an AI assistant; label any AI-assisted results separately.

## Contribute

[Submit a benchmark result](https://github.com/zynoveros-web/OverGlass/issues/new) or [browse existing issues](https://github.com/zynoveros-web/OverGlass/issues).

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
Measured FPS and test duration:
Effect pass / fail / untested:
Score and scoring notes:
Known limitations:
```

</details>

## Roadmap

- [x] Publish the shared benchmark prompt
- [x] Publish a scoring rubric
- [ ] Collect reproducible community submissions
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
