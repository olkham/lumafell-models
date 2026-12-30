Copies of the AI models that [Lumafell](https://github.com/olkham/lumafell) uses, so that the app does not depend on the places they came from. The app downloads them from here and checks every file against its own list of checksums. `SHA256SUMS` has the same checksums.

Lumafell did not make these models. Thank you to the people who did. The full license texts are in `licenses.zip`.

| File | Model and authors | License | Came from | Changed here |
| --- | --- | --- | --- | --- |
| sam21-tiny-encoder, sam21-tiny-decoder | [SAM 2.1 Tiny](https://github.com/facebookresearch/sam2), Meta | Apache 2.0 | [darktable-ai 5.6.0](https://github.com/darktable-org/darktable-ai/releases/tag/release-5.6.0) | weights with 16 bits |
| isnet-general-use | [IS-Net](https://github.com/xuebinqin/DIS), Xuebin Qin and others | Apache 2.0 for the code; the weights are not mentioned separately, and the training photos (DIS5K) are for non-commercial use | [rembg](https://github.com/danielgatis/rembg/releases/tag/v0.0.0) | weights with 16 bits, one output only |
| skyseg-small | [Sky Segmentation](https://github.com/xiongzhu666/Sky-Segmentation-and-Post-processing), xiongzhu666 | MIT | the same repository | converted from ncnn, weights with 16 bits |
| scene-ade20k | [DeepLab v3+](https://github.com/tensorflow/models/blob/master/research/deeplab/g3doc/model_zoo.md), Xception 65 for ADE20K, Google | Apache 2.0 | TensorFlow's model zoo | converted from its frozen graph (`sub_7` to `logits/semantic/BiasAdd`), weights with 16 bits |
| people-parts | [MediaPipe Selfie Multiclass](https://ai.google.dev/edge/mediapipe/solutions/vision/image_segmenter), Google | Apache 2.0 | storage.googleapis.com/mediapipe-models | converted from TensorFlow Lite |
| depth-anything-v2-small | [Depth Anything V2 Small](https://github.com/DepthAnything/Depth-Anything-V2), Lihe Yang and others | Apache 2.0 | [Depth-Anything-ONNX 2.0.0](https://github.com/fabio-sim/Depth-Anything-ONNX) | weights with 16 bits |
| clip-image, clip-text | [TinyCLIP](https://github.com/wkcn/TinyCLIP) ViT-40M/32, Microsoft | MIT | the releases of the same repository | converted from PyTorch, weights with 8 bits, word ids in two parts |
| rawnind-bayer | [RawNIND](https://github.com/trougnouf/rawnind_jddc) UtNet2, Benoit Brummer and Christophe De Vleeschouwer | GPL 3.0 | [darktable-ai 5.6.0](https://github.com/darktable-org/darktable-ai/releases/tag/release-5.6.0) | weights with 16 bits |

## Source for the model under the GPL

- `rawnind-bayer-full.onnx`: the model as it was before the change, with 32 bits.
- `gpl-sources.zip`: its training code, darktable-ai's scripts that turned it into an ONNX file (without the sample photos), and the script that made the smaller file here:
  `python make_half.py FOLDER_WITH_THE_FULL_MODEL TO rawnind-bayer`, after removing `-full` from the name. It gives exactly the file of this release.

There is no warranty of any kind, as the licenses say.
