Copies of the AI models that [Lumafell](https://github.com/olkham/lumafell) uses to find the subject of a photo, so that the app does not depend on the places they came from. The app checks every file against its own list of checksums. `SHA256SUMS` has the same checksums.

Lumafell did not make these models. Thank you to the people who did. The full license texts are in `licenses.zip`, the script that changed the files in `scripts.zip`.

| File | Model and authors | License | Came from | Changed here |
| --- | --- | --- | --- | --- |
| rfdetr-seg-nano | [RF-DETR Seg Nano](https://github.com/roboflow/rf-detr), Roboflow | Apache 2.0, for the model too | storage.googleapis.com/rfdetr/rf-detr-seg-n-ft.pth | converted from PyTorch, weights with 16 bits (`make_subject.py`) |
| u2netp | [U²-Net](https://github.com/xuebinqin/U-2-Net) (small), Xuebin Qin and others | Apache 2.0 for the repository; the weights are not mentioned separately, and the training photos (DUTS, taken from ImageNet) have no stated license | [rembg](https://github.com/danielgatis/rembg/releases/tag/v0.0.0) | weights with 16 bits, one output only (`make_subject.py`) |

There is no warranty of any kind, as the licenses say.
