# VeriPulse

**On-Device Bio-Acoustic & Cognitive UPI Payment Firewall for Android**  
*iQOO Builders Cup – India Edition (2026) | Track: FinTech and Commerce*

VeriPulse is a 100% on-device Android security engine designed for flagship mobile silicon (iQOO 16). It detects real-time AI deepfake video calls through facial blood-flow telemetry (rPPG), catches neural voice clones in under 20 ms, flags Indian-language "Digital Arrest" coercion offline, and locks high-risk UPI transactions before money leaves the bank — with zero audio or video ever leaving the device.

---

## 1. Problem Statement

India crossed **55.49 crore UPI users** in 2026, while cyber-financial fraud scaled to **24.02 lakh NCRP complaints** and **₹22,495 crore** in reported losses in 2025 (MHA/NCRP). "Digital Arrest" and impersonation scams grew **21.2x in financial losses** between 2022 and 2024.

Current defenses fail for three structural reasons:
1. **Visual deepfake detectors break on 2026 models:** Real-time diffusion avatars no longer leave obvious pixel-blending artifacts.
2. **Cloud call-scanning is a privacy non-starter:** Streaming private video/voice calls to external servers violates user trust and India's DPDP Act.
3. **Disconnected security layers:** Caller-ID apps do not protect the UPI payment screen, and UPI apps have no visibility into an active coerced video call.

---

## 2. System Overview

VeriPulse runs four parallel local pipelines on the phone and fuses them into a single real-time Threat Score (0–100). Everything runs locally in Airplane Mode.

```mermaid
flowchart TB
    subgraph INPUT["iQOO 16 Local Inputs (0 Bytes to Cloud)"]
        A1["MediaProjection / Camera2\n60 FPS Video Frames"]
        A2["AudioPlaybackCapture / Dual Mics\n48 kHz Rolling PCM"]
        A3["Local Streaming ASR\nWhisper-Tiny / Moonshine INT8"]
    end

    subgraph ENGINES["On-Device Inference Engines"]
        E1["Engine 1: rPPG Vision\nAdreno 850 GPU + C++ POS FFT\n3 Facial ROIs (42-180 BPM)"]
        E2["Engine 2: Vocoder Forensics\nHexagon NPU + INT8 Light-CNN\nLFCC & Phase (<18 ms)"]
        E3["Engine 3: Coercion SLM\nHexagon NPU + Qwen2.5-1.5B INT4\n4-Stage Scam Kill-Chain"]
    end

    FUSION{"Multi-Modal Threat Fusion\n(Score: 0 - 100)"}

    subgraph GUARD["Engine 4: OS-Level UPI Guard"]
        G1["UPI / QR / Screen-Share Overlay Lock"]
        G2["AAC Dual-Axis Haptic Alert"]
        G3["120s Biometric / Guardian Co-Sign"]
        G4["StrongBox-Signed 1930 / NCRP Log"]
    end

    A1 --> E1 --> FUSION
    A2 --> E2 --> FUSION
    A2 --> A3 --> E3 --> FUSION
    FUSION -->|"Score > 80 + UPI/QR Active"| GUARD
```

---

## 3. Why Mobile-First (iQOO 16 Hardware Utilization)

This system cannot run as a web app. It relies on direct hardware access and heterogeneous compute across the iQOO 16:

| Hardware Component | Role in VeriPulse | Target Budget |
| :--- | :--- | :--- |
| **Snapdragon 8 Elite Gen 6 + Hexagon NPU** | INT8 Vocoder CNN, INT8 ASR, INT4 Coercion SLM (`llama.cpp` / QNN) | `<18 ms` audio, `30+ tok/s` SLM |
| **Adreno 850 GPU** | MediaPipe Face Landmarker GPU delegate + 60 FPS ECG overlay | `60 FPS` (`<12 ms/frame`) |
| **LPDDR5X RAM** | Concurrent resident weights without swap | `<2.2 GB` peak RAM |
| **AAC 091640 Dual-Axis Haptics** | Distinct tactile alert to interrupt user panic during coercion | `<5 ms` trigger |
| **Ultrasonic Fingerprint + StrongBox** | Biometric cooldown override + ECDSA hardware-signed evidence | Tamper-evident 1930 dossier |
| **OriginOS 7 / Android 17** | Floating Threat HUD + UPI payment flow guard | `<41°C` sustained thermal cap |

---

## 4. Core Modules

### Engine 1: Pulse-in-Pixels rPPG Deepfake Detector
Living faces show microscopic green-channel reflectance changes driven by arterial blood flow (`0.7–3.0 Hz`, `42–180 BPM`). VeriPulse tracks three facial zones (forehead, left cheek, right cheek) at 60 FPS, applies Plane-Orthogonal-to-Skin (POS) projection in C++ NDK to cancel lighting shifts, and checks cross-ROI phase coherence. Real humans produce a synchronized cardiac rhythm; synthetic avatars produce flatline or spatially incoherent noise.

### Engine 2: Sub-20ms Neural Vocoder Forensics
Uses `AudioPlaybackCapture` (with an echo-cancelled speakerphone mic fallback for stock unrooted Android) to sample rolling 2-second audio windows. Extracts LFCC and phase features and runs a quantized INT8 Light-CNN on the Hexagon NPU to detect neural vocoder artifacts (ElevenLabs, RVC, XTTS) in under 18 ms.

### Engine 3: Offline Indian Coercion SLM
Even when a scammer is a real human, Digital Arrest and KYC scams follow a four-stage pattern: **Authority Impersonation → Artificial Urgency → Isolation/Secrecy → UPI Extraction**. Local INT8 ASR pipes transcripts into an INT4 quantized SLM (`Qwen2.5-1.5B-Instruct` or `Llama-3.2-1B`) supporting English, Hindi, Hinglish, and Tamil/Tanglish completely offline.

### Engine 4: Autonomous UPI Circuit-Breaker & StrongBox Vault
When the fused Threat Score exceeds `80/100` and the user opens a UPI app (GPay, PhonePe, Paytm, BHIM), scans a payment QR, or runs a screen-share tool (AnyDesk), VeriPulse triggers a haptic alarm, enforces a 120-second biometric or Family Guardian cooldown, and signs a 1930/NCRP-compatible forensic log using Android StrongBox.

---

## 5. Business Model & Deployment

1. **OEM System Engine (Primary):** Pre-installed native security module for iQOO / vivo OriginOS, avoiding Play Store accessibility restrictions and adding a clear flagship differentiator.
2. **B2B Bank & UPI SDK:** On-device fraud SDK for Indian banks and UPI TPAPs, compatible with DoT's Digital Intelligence Platform (DIP) and Financial Fraud Risk Indicator (FRI).
3. **Family Shield (₹99/month):** Consumer tier enabling Trusted Guardian Co-Sign alerts for elderly family members.

---

## 6. Build Roadmap

- **Round 1 (Idea):** System design, rPPG/DSP math spec, quantization memory budget, and GTM plan.
- **Round 2 (Prototype):** Working Android APK with live 60 FPS C++ POS-rPPG, INT8 Vocoder CNN, INT4 Coercion SLM, UPI overlay guard, and an integrated Silicon Telemetry HUD.
- **Final (iQOO 16):** End-to-end live interception demo in Airplane Mode (`TX: 0 B | RX: 0 B`) with live biometric pulse verification.

For full mathematical equations, quantization tables, and thread architecture, see [ARCHITECTURE.md](./ARCHITECTURE.md).
