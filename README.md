# DigiBoard Artifact

This repository collects the code and model files for the paper *DigiBoard: Occlusion-Free Whiteboard Digitization at the Edge*. It contains only this README; the implementation lives in the two repositories below.

## Repositories

- **[Digiboard-ios](https://github.com/Me106y/Digiboard-ios)** — the native iOS implementation. It contains the Swift, Metal, and Core ML code for camera input, portrait segmentation, temporal background restoration, image enhancement, and the on-device evaluation tools.
- **[PaddleSeg](https://github.com/Me106y/PaddleSeg)** — a PaddleSeg fork with the training code, paper-specific configurations, ablation settings, and saved checkpoints used for the segmentation experiments.

## Running the code

The iOS build and test commands are in the [Digiboard-ios README](https://github.com/Me106y/Digiboard-ios#readme). The repository also includes a recorded whiteboard clip for testing without a camera.

For training and evaluation, the [paper configuration index](https://github.com/Me106y/PaddleSeg/blob/main/configs/paper/README.md) maps each row of the comparison and ablation tables to a configuration and its measured mIoU. The checkpoints currently included in the fork are under [`weights/`](https://github.com/Me106y/PaddleSeg/tree/main/weights).

The PP-HumanSeg14K dataset is not redistributed here. Download it separately according to its original distribution terms before running training or validation.

## Licenses

The repositories keep separate licenses: Digiboard-ios is released under [GPL-3.0](https://github.com/Me106y/Digiboard-ios/blob/main/LICENSE), and PaddleSeg is released under [Apache-2.0](https://github.com/Me106y/PaddleSeg/blob/main/LICENSE).
