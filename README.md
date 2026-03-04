# Aaryans Nepal - Learning with AI

Documentation of my learning journey with AI assistance for IoT development during Spring 2026.

## Overview

This repository tracks my learning with AI assistance (primarily Claude) as I develop the **IoT Ergonomic Posture Monitor** on a Raspberry Pi 5. Two learning domains:

1. **Software**: Python Computer Vision (OpenCV & MediaPipe) — how camera geometry affects metric selection, Z-axis depth data, and real-time pose scoring
2. **Hardware**: Raspberry Pi Camera & GPIO Integration — edge AI deployment without GPU or cloud

---

## Learning Topic 1: Python Computer Vision (OpenCV & MediaPipe)

### Why

The posture monitor needs to capture video, run pose estimation, extract body landmarks, compute posture metrics, and score deviations in real-time on a Pi 5. I had basic Python experience but no exposure to computer vision, video stream processing, or landmark-based geometry.

### What I Learned (Sprint 1)

- How MediaPipe's BlazePose model works (two-stage: detector → landmark tracker)
- The 33-landmark coordinate system (x, y normalized 0-1; z depth relative to hips; visibility confidence)
- **Why X/Y metrics fail for front-facing cameras** — slouching is Z-axis movement, not lateral. Built a diagnostic script that proved head_forward (X-based) changed by 0.003 while nose_z_depth changed by 0.062 and face_size doubled.
- Replaced broken metrics with 5 data-driven ones: nose_y, nose_z_depth, ear_z_depth, face_size, shoulder_tilt
- Visibility gating — MediaPipe always outputs 33 landmarks even when guessing; skip frames where key points < 0.5 confidence
- Frame-to-frame tracking vs per-frame detection (static_image_mode=False skips the detector after frame 1)
- Flask MJPEG streaming for headless Pi video output

### Sprint 2 Goals

- Train a scikit-learn classifier on labeled posture data to replace hand-tuned thresholds
- Optimize real-time pipeline with live Pi Camera input

---

## Learning Topic 2: Raspberry Pi Camera & GPIO Integration

### Why

The system runs entirely on-device — no cloud, no GPU. I needed to learn how to configure a Pi 5 for continuous AI inference, manage camera input, wire physical alerts, and enable remote access.

### What I Learned (Sprint 1)

- Pi 5 setup, SSH, headless operation via ZeroTier VPN (virtual IP for remote access from anywhere)
- Pi Camera Module 2 uses a 15-pin connector; Pi 5 has a 22-pin port — needs an adapter (still waiting on delivery)
- Temporary workaround: phone-recorded video as input; all scoring logic is camera-agnostic
- GPIO buzzer (GPIO 17) with gpiozero for posture alerts
- Video rotation handling (phone videos record with metadata rotation that breaks coordinate systems)
- **ZeroTier is not a public IP** — learned this the hard way during a live presentation. Only devices on the same ZeroTier network can reach the virtual IP.

### Sprint 2 Goals

- Switch to live Pi Camera Module 2 feed once adapter arrives
- Benchmark thermal performance over extended sessions
- Set up systemd auto-start service

---

## Key Lessons About Learning with AI

- AI models are great "yes men." Claude validated my theft detection project until I questioned it — then immediately agreed it was flawed and listed every problem. Taught me to challenge AI feedback instead of taking it at face value.
- AI is best for explaining *why* something works, not just *how*. Understanding that MediaPipe skips the detector on subsequent frames explained why first-frame latency was 200ms but steady-state was 80ms.
- Always verify with data. AI suggested X/Y metrics would work. A 20-line diagnostic script proved they were useless. The data, not the AI, drove the correct solution.

---

## AI Tools Used

- **Claude (Anthropic)**: Primary — explanations, debugging, architecture decisions, code generation
- **ChatGPT**: Alternative perspectives on complex problems
- **GitHub Copilot**: Code completion

---

## Resources

- [MediaPipe Pose Guide](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker)
- [OpenCV Documentation](https://docs.opencv.org/)
- [Picamera2 Library](https://github.com/raspberrypi/picamera2)
- [GPIO Zero Documentation](https://gpiozero.readthedocs.io/)
- [Raspberry Pi 5 Documentation](https://www.raspberrypi.com/documentation/)

---

## Author

**Aaryans Nepal**
GitHub: [@AaryansNepal](https://github.com/AaryansNepal)
Course: CSC 494 - IoT (Spring 2026) — Northern Kentucky University
Project Repository: [CSC-494_Project](https://github.com/AaryansNepal/CSC-494_Project)

**Last Updated**: March 2026
