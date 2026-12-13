# Multimodal Edge AI Pipeline (`MobileNetV2` + `coconutDetector`)

## Vision Model Specification
- **Artifact:** Edge Impulse `MobileNetV2 160x160 1.0` quantized TFLite (`9.11 MB`).
- **Input Normalization:** Embedded `TFLITE_METADATA` (`mean = 0`, `std = 255`) normalizing RGB `[0, 1]`.
- **Classes:** `0: BAD_COCONUT`, `1: GOOD_COCONUT`.
- **Execution:** Offline `@mediapipe/tasks-vision` WASM / WebView runtime for Photo & 6s 360-degree Video sampling.

## Strict No-Coconut 0% Guard (`coconutDetector`)
- Rejects covered lenses, flat dark/bright surfaces, screens, and non-coconut objects using luma std (`< 16`), edge gradient (`< 3.6`), zero-gradient ratio (`> 0.58`), and coir/coconut color ratio (`< 0.22`).
- Corroborates Photo + Video frames + 10s Acoustic tap resonance (`40% Photo / 40% Video / 20% Sound`) and forces `0%` (`NO_COCONUT_SUBJECT` / `REJECT`) across all modality cards when no coconut is present.
