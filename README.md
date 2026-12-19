# hodo-assets

Public files for the **HODO** kids Quran app (`com.kaizenzrl.hodo`).

## ear/hodo-ear-quran-base-q5.bin
On-device listening model for the "HODO follows my reading" feature. It runs fully on the phone (offline); the child's voice never leaves the device.

- Source: [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) (Apache-2.0), fine-tuned from [openai/whisper-base](https://github.com/openai/whisper) (MIT).
- Converted to whisper.cpp ggml format and quantized to q5_1.
- Size: 59,707,625 bytes. SHA-256 in `hodo-ear-quran-base-q5.sha256`.

## tilawa/ort-1.30.0-simd-threaded.wasm
WebAssembly runtime of [onnxruntime-web](https://github.com/microsoft/onnxruntime) 1.30.0 (MIT), used by the HODO app to run the [Tilawa](https://github.com/yazinsai/tilawa) recitation engine (MIT) on the phone, offline. Size: 14,239,897 bytes.
