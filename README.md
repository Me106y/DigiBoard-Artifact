# DigiBoard Research Artifact

This repository is the entry point for the **DigiBoard: Occlusion-Free Whiteboard Digitization at the Edge** research artifact. It links the two components needed to inspect, run, and reproduce the work.

## Repositories

| Part | Repository | Contents |
|---|---|---|
| iOS runtime and deployment | [Me106y/Digiboard-ios](https://github.com/Me106y/Digiboard-ios) | Native Swift / Metal / Core ML implementation of the on-device DigiBoard pipeline: camera input, portrait segmentation, temporal background restoration, image enhancement, and on-device evaluation tools. |
| Training, configurations, and weights | [Me106y/PaddleSeg](https://github.com/Me106y/PaddleSeg) | PaddleSeg fork containing the EASPP segmentation training code, paper-specific configs, ablations, and archived checkpoints. |

## Where to start

### Run the iOS system

Follow the [Digiboard-ios README](https://github.com/Me106y/Digiboard-ios#readme) for the Xcode project, build and test commands, sample video, and runtime-resource instrumentation.

### Inspect or reproduce the training results

In [Me106y/PaddleSeg](https://github.com/Me106y/PaddleSeg), start with:

- [Paper table-to-config map](https://github.com/Me106y/PaddleSeg/blob/main/configs/paper/README.md) — comparison and ablation configurations with their reported mIoU values;
- [Checkpoint archive](https://github.com/Me106y/PaddleSeg/blob/main/weights/README.md) — available weights and their structure checks;
- [Experiment runbook](https://github.com/Me106y/PaddleSeg/blob/main/docs/experiment-runbook.md) — environment, validation commands, and known limits of the current archive.

The PP-HumanSeg14K dataset is not redistributed here; prepare it according to its original distribution terms before running training or validation.

## License

Each linked repository keeps its own license:

- [Digiboard-ios](https://github.com/Me106y/Digiboard-ios/blob/main/LICENSE): **GPL-3.0**;
- [PaddleSeg](https://github.com/Me106y/PaddleSeg/blob/main/LICENSE): **Apache-2.0**.
