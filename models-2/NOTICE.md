Copies of the AI models that [Lumafell](https://github.com/olkham/lumafell) uses for faces and for removing objects, so that the app does not depend on the places they came from. The app checks every file against its own list of checksums. `SHA256SUMS` has the same checksums.

Lumafell did not make these models. Thank you to the people who did. The full license texts are in `licenses.zip`, the scripts that changed the files in `scripts.zip`.

| File | Model and authors | License | Came from | Changed here |
| --- | --- | --- | --- | --- |
| lama-512 | [LaMa](https://github.com/advimman/lama) (big-lama), Roman Suvorov and others | Apache 2.0; learned from the Places photos | [Sanster/models](https://github.com/Sanster/models/releases/tag/add_big_lama) | rebuilt for 512 x 512 pixels and the app's input, weights with 16 bits (`make_lama.py`) |
| faces-yunet | [YuNet](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet), Shiqi Yu and others | MIT; learned from the WIDER FACE photos | OpenCV Zoo, `face_detection_yunet_2023mar.onnx` | nothing |
| face-auraface | [AuraFace](https://huggingface.co/fal/AuraFace-v1), fal | Apache 2.0; its photos are not named, only as a commercial dataset | [yakhyo/auraface-onnx](https://github.com/yakhyo/auraface-onnx/releases/tag/weights) | weights with 8 bits (`make_faces.py`) |
| face-mesh | [MediaPipe Face Mesh](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker), Google | Apache 2.0 | storage.googleapis.com/mediapipe-models, in `face_landmarker.task` | converted from TensorFlow Lite, weights with 16 bits (`make_faces.py`) |

There is no warranty of any kind, as the licenses say.
