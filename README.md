# AI Trainer V3 updates

This repository hosts signed updates for compatible Windows x64 installations of AI Trainer V3.

## [AI Trainer 3.1.63](https://github.com/xgt2010x-a11y/ai-training-updates/releases/tag/v3.1.63)

Open **Updates** in V3, check for updates and download. Choose **Install and restart** when you are ready to stop video and controls. The ZIP is designed for the in-app updater and requires an existing V3 installation. Profiles, timing values, pairings, device settings, local models and recordings stay on each PC.

### RF-DETR Large

This update includes the RF-DETR Large meter detector and a separate timing model. To try it, turn controls off, open **Timing**, choose **YOLO Release (GPU)** or **YOLO Green Pin (GPU)**, select **RF-DETR Large** and apply. The optional RF + Noble-style mode requires 1080p. Existing compatible TensorRT setups take priority. Other PCs use DirectML on a compatible GPU. Performance varies by hardware. The DirectML detector does not require a Python environment.

The update also includes Titan connection and release fixes, separate Regular and L2 timing adjustments, a shot dashboard, rolling logs and local system health reports. It does not program the Titan or change memory slots. Find the health reports and pause control under **Help & logs**. Grading needs readable feedback and Windows English OCR. Offline test results do not predict live shot accuracy.

### What is public

The two release assets are a signed manifest and a compiled update ZIP that includes the RF-DETR and timing model weights. The RF-DETR Large detection model is distributed under the [Apache 2.0 license](https://rfdetr.roboflow.com/latest/learn/pretrained/). Training images, user settings, private V3 project source, YOLO weights and machine-specific TensorRT engines are excluded.

GitHub creates source archives from this repository automatically. They contain the public README and publishing workflow. The private V3 application project is kept separately.
