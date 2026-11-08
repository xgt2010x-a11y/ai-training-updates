# AI Trainer V3 updates

This public repository contains signed, compiled update downloads and update-hosting instructions. V3 application project source, personal settings, recordings and credentials are not published here.

## Latest update

[AI Trainer 3.1.62](https://github.com/xgt2010x-a11y/ai-training-updates/releases/tag/v3.1.62) fixes a Titan CV Predictive timing bug that could delay a due release until another controller report or video frame arrived. It also includes current-pixel meter recovery, local feedback-log improvements and cumulative Titan + P5G integration. The selected shooting method remains the only release timer.

In an existing compatible V3 installation, open **Updates**, check for updates and download. Choose **Install and restart** when ready. Each computer keeps its own profiles, capture and controller settings, timing values, pairings, recordings, installed models and TensorRT configuration.

This is a program-component update for an existing installation. Its ZIP is an updater payload, not a fresh standalone installation. It contains no V3 project source, trained models, machine-specific engines or third-party runtimes. Optional YOLO assistance requires a compatible model already installed locally; without one, native meter tracking continues. Separately obtained models and runtimes retain their own license requirements. The newly trained private model is not included in this public release.

Offline runtime, desktop, generated-pixel and updater checks passed. Live shooting has not been tested for 3.1.62; no shooting-success percentage is claimed.

## Repository contents

Release assets contain the signed `stable.json` manifest and the compiled component ZIP. The Git repository itself contains this README and the update-hosting workflow. GitHub's automatically generated source archives contain those repository files, not the private V3 application project.

[Latest release](https://github.com/xgt2010x-a11y/ai-training-updates/releases/latest)
