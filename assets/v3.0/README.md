Place model artifacts here so they're served at `/models/...`.

Required files for pix2tex client:
- `pix2tex_encoder.onnx` - encoder ONNX model
- `pix2tex_decoder.onnx` - decoder ONNX model
- `pix2tex_vocab.json`  - tokenizer array mapping ids -> tokens
- `pix2tex_config.json` - config: token ids and sequence settings

Required files for the PaddleOCR-compatible client:
- paddle_det.onnx
- paddle_rec.onnx
- paddle_rec_vocab.json
- paddle_ocr_config.json

These can be populated by running scripts/download_and_convert_paddle.py.
The downloader fetches the official RapidOCR ONNX exports from ModelScope.

Notes:
- Use ONNX quantization tools to reduce model size before shipping.
- For local testing drop these files into `public/models/` and open the app.
