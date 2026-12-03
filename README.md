# Circle to Share — OCR models

Model files downloaded on demand by the [Circle to Share](https://github.com/Prismatic-Lab/circle-to-share) Android app (since v0.3.9). They are **not** bundled in the APK; the app fetches them once into its private storage and checks each file's SHA-256.

Files are byte-for-byte copies of the upstream releases. The app pins every URL to a fixed commit of this repository.

| File | Use | Upstream |
|---|---|---|
| `ocr/ch_PP-OCRv3_det_infer.onnx` | text detection | PaddleOCR PP-OCRv3 det, ONNX as shipped in [RapidAI/RapidOcrAndroidOnnx](https://github.com/RapidAI/RapidOcrAndroidOnnx) 1.3.0 |
| `ocr/ch_ppocr_mobile_v2.0_cls_infer.onnx` | text-line orientation | PaddleOCR mobile v2.0 cls, same source |
| `ocr/PP-OCRv6_tiny_rec.onnx` | text recognition | [PaddlePaddle/PP-OCRv6_tiny_rec_onnx](https://huggingface.co/PaddlePaddle/PP-OCRv6_tiny_rec_onnx) `inference.onnx` @ `2612ab37152ae0a677521bae4e1e3d4fb4cf7c30` |
| `ocr/PP-OCRv6_tiny_rec.inference.yml` | upstream config (reference) | same repo, `inference.yml` |
| `ocr/ppocrv6_tiny_keys.txt` | recognition dictionary | `PostProcess.character_dict` from the `inference.yml` above, one entry per line (6904 entries) |

SHA-256 checksums: see `SHA256SUMS`.

## License and attribution

All models are from [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) by PaddlePaddle (Baidu) and are released under the **Apache License 2.0** (see `LICENSE`). The ONNX conversions of the det/cls models come from RapidAI's RapidOcrAndroidOnnx (Apache-2.0). No changes were made to the model weights.
