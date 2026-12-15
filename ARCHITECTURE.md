# VeriPulse — Technical Architecture & Quantization Spec

This document details the native Android pipeline, signal-processing math, quantization targets, and hardware profiling plan for VeriPulse on the iQOO 16.

---

## 1. Threading & Inference Pipeline

VeriPulse runs four asynchronous native threads feeding a Multi-Modal Threat Fusion engine on Android 17 (API 37).

### Thread A: Optical rPPG Engine (C++ NDK + Adreno 850 GPU)
1. **Capture:** `MediaProjection` virtual display (for live video calls) or `Camera2` `YUV_420_888` stream (for KYC/in-person checks) at 30–60 FPS.
2. **ROI Tracking:** MediaPipe Face Landmarker (GPU delegate) isolates three vascular zones:
   - $R_1$: Forehead
   - $R_2$: Left cheek
   - $R_3$: Right cheek
3. **POS (Plane-Orthogonal-to-Skin) Projection (C++ JNI / NEON):**
   Over a rolling window of $L = 128$ frames, compute temporally normalized RGB traces $\mathbf{C}_n(t) = \frac{\mathbf{C}(t)}{\mu(\mathbf{C})} - 1$, then project onto orthogonal chrominance planes to reject ambient lighting changes:
   - $S_1(t) = G_n(t) - B_n(t)$
   - $S_2(t) = G_n(t) + B_n(t) - 2R_n(t)$
   - $h(t) = S_1(t) + \frac{\sigma(S_1)}{\sigma(S_2)} S_2(t)$
4. **Filtering & Coherence:**
   - 4th-order zero-phase Butterworth bandpass filter: $0.7\text{ Hz} - 3.0\text{ Hz}$ ($42 - 180\text{ BPM}$).
   - Welch Power Spectral Density (PSD) SNR + pairwise Cross-ROI Phase Coherence ($\rho_{12}, \rho_{23}, \rho_{13}$).
   - Output: Vision synthetic risk probability $P_{\text{vision}}$.

---

### Thread B: Neural Vocoder Forensics (Hexagon NPU / LiteRT)
1. **Dual-Path Audio Acquisition (Unrooted Stock Android):**
   - Primary: `AudioPlaybackCapture` API for supported VoIP apps.
   - Fallback: `AudioRecord` capturing speakerphone output with C++ Acoustic Echo Cancellation (AEC).
2. **Features:** 2-second rolling PCM window (50% overlap, 16 kHz) → 60-dim LFCC + delta + double-delta targeting `4–8 kHz` vocoder phase artifacts.
3. **Model:** Light-CNN / RawNet-Lite quantized via post-training full-integer quantization (**FP32 → INT8**, `~4.2 MB`) running on LiteRT / ONNX Runtime QNN Delegate.
4. **Latency:** `<18 ms` per 2-second window. Output: Audio synthetic probability $P_{\text{audio}}$.

---

### Thread C: Offline Indian Coercion SLM (INT8 ASR + INT4 GGUF)
1. **Local ASR:** Moonshine-Tiny or Whisper-Tiny (INT8, `~45 MB`) transcribing 5-second rolling chunks across English, Hindi, Hinglish, and Tamil/Tanglish.
2. **Coercion Classifier:** `Qwen2.5-1.5B-Instruct` (INT4 `Q4_K_M` GGUF, `~1.05 GB`) running via `llama.cpp` with grammar-constrained JSON output (`<350 ms`):
   ```json
   {
     "authority_impersonation": 0.94,
     "artificial_urgency": 0.91,
     "isolation_secrecy": 0.88,
     "payment_extraction": 0.96,
     "kill_chain_stage": 4,
     "coercion_score": 0.95
   }
   ```

---

### Thread D: Threat Fusion & UPI Circuit-Breaker
1. **Adaptive Fusion:**
   - Video call: $T = 0.40 \cdot P_{\text{vision}} + 0.25 \cdot P_{\text{audio}} + 0.35 \cdot P_{\text{coercion}}$
   - Audio-only / poor-lighting fallback: $T = 0.40 \cdot P_{\text{audio}} + 0.60 \cdot P_{\text{coercion}}$
2. **Payment Context Guard:** On-device ML Kit OCR + Activity monitor detects UPI payment sheets, QR scanners, and remote-access apps when $T \ge 0.80$.
3. **Intervention & Logging:**
   - Triggers AAC 091640 dual-axis haptic pattern and 120-second cooldown overlay (unlockable via Ultrasonic Fingerprint or Family Guardian Co-Sign).
   - Signs SHA-256 anomaly telemetry with an Android Keystore StrongBox ECDSA P-256 key for 1930 / NCRP / DoT FRI submission.

---

## 2. Memory, Quantization & Thermal Budget (iQOO 16)

| Component | Precision | Size | Peak RAM | Delegate | Target Speed |
| :--- | :---: | :---: | :---: | :--- | :--- |
| MediaPipe Face Landmarker | FP16 | ~4 MB | ~140 MB | Adreno 850 GPU | 60 FPS (`<10 ms`) |
| C++ POS-rPPG FFT | FP32 | Native `.so` | ~25 MB | CPU NEON | `<2 ms` / window |
| Vocoder Forensics CNN | INT8 | ~4.2 MB | ~65 MB | Hexagon NPU (QNN) | `<18 ms` / 2s clip |
| Local Streaming ASR | INT8 | ~45 MB | ~210 MB | Hexagon NPU / CPU | `<120 ms` / 5s chunk |
| Coercion SLM (1.5B) | INT4 (`Q4_K_M`) | ~1.05 GB | ~1.45 GB | NPU / ARMv9 | `30+ tok/s` (`<350 ms`) |
| **Total Concurrent System** | **Hybrid** | **~1.11 GB** | **~1.95 GB** | **Heterogeneous** | **<41°C Sustained** |

---

## 3. On-Device Profiling HUD (Judge Mode)

An optional developer overlay reads live system counters (`ActivityManager`, `BatteryManager`, `ThermalManager`, `TrafficStats`) to verify:
- Live GPU frame time and rPPG BPM / SNR waveform
- Live NPU inference latency (Vocoder CNN ms and SLM `tok/s`)
- Live PSS RAM (MB), battery draw (mW), and SoC skin temperature (°C)
- Live app UID network counter confirming `TX: 0 B | RX: 0 B` in Airplane Mode
