# OverGlass in Visual Studio Code

Use OverGlass locally without an AI subscription, chatbot, or AI extension. The benchmark prompt and rubric are plain files; you can read them, implement your own experiment, and record results in VS Code.

## Get started

1. Install [Visual Studio Code](https://code.visualstudio.com/) and [Git](https://git-scm.com/).
2. Open a terminal and run:

```sh
git clone https://github.com/zynoveros-web/OverGlass.git
cd OverGlass
code .
```

If the `code` command is unavailable, open VS Code, choose **File → Open Folder**, and select the cloned OverGlass folder.

3. Open `benchmark/prompt.txt` to read the challenge and `README.md` for the rubric.
4. Create a folder for your implementation, write the code yourself, and run it using the appropriate runtime or browser for your chosen platform.
5. Record your device, platform, test duration, measurements, and limitations. Submit your results through the project's GitHub issues.

## What is included?

This repository contains benchmark materials and project artwork, not a packaged VS Code extension or a ready-to-run glass application. Opening the folder does not install an app or generate an implementation. No AI tools are required to use the materials.

## Optional AI workflow

If you choose to use an AI assistant, give it the same benchmark prompt and record the model, version, plan, and test conditions. Keep AI-assisted and manually written results clearly labeled so comparisons remain fair.

## Troubleshooting

- **Git not found:** Install Git, then reopen your terminal.
- **code not found:** Open the folder through the VS Code menu instead.
- **No app launches:** The repository is a benchmark, not a finished executable. Build an implementation for your chosen platform first.
