# Aaryans Nepal — Learning with AI

Documentation of my learning journey with AI assistance for IoT development during Spring 2026.

## Overview

This repository tracks what I learned — with AI help (primarily Claude, plus ChatGPT and GitHub Copilot) — while building the **IoT Ergonomic Posture Monitor** on a Raspberry Pi 5. Two learning domains, one Marp PDF each:

1. **Software** — Python Computer Vision with OpenCV and MediaPipe for real-time pose estimation
2. **Hardware** — Raspberry Pi Camera and GPIO integration for on-device AI deployment

## Marp PDFs

- **Topic 1 — Python Computer Vision with MediaPipe:** [`learning_with_ai_topic1.pdf`](./learning_with_ai_topic1.pdf) ([source](./learning_with_ai_topic1.md))
- **Topic 2 — Pi Camera and GPIO for On-Device AI:** [`learning_with_ai_topic2.pdf`](./learning_with_ai_topic2.pdf) ([source](./learning_with_ai_topic2.md))

Slides are authored in Marp markdown and exported to PDF with `marp-cli`.

---

## Topic 1 — Python Computer Vision (OpenCV + MediaPipe)

### Why

The posture monitor captures video, runs pose estimation, extracts body landmarks, computes 5 weighted posture metrics, and scores deviations in real time on a Pi 5 CPU. I had basic Python experience but no exposure to computer vision, video streaming, or landmark geometry.

### What I learned

- How MediaPipe's **BlazePose** works as a two-stage network: detector → landmark tracker. After frame 1, the detector is skipped and tracking continues from the previous pose — that's the reason steady-state FPS jumps to 8-12 on the Pi 5 CPU.
- The 33-landmark coordinate system: `x, y` normalized 0-1, `z` depth relative to the hip midpoint, `visibility` confidence 0-1.
- **Why X/Y metrics fail for front-facing cameras** — slouching is Z-axis movement (head toward camera), not lateral. A diagnostic script proved `head_forward` (X-based) changed by only **0.003** while `nose_z_depth` changed by **0.062** and `face_size` **doubled**.
- Rebuilt the detector around 5 data-driven metrics: `nose_y`, `nose_z_depth`, `ear_z_depth`, `face_size`, `shoulder_tilt` — weighted 30 / 25 / 20 / 15 / 10.
- **Visibility gating** — MediaPipe always outputs 33 landmarks even when guessing. Reject frames where any key point is below 0.5 confidence, or you get wild false positives.
- Frame-to-frame tracking vs per-frame detection (`static_image_mode=False` skips the heavy detector after frame 1).
- Flask MJPEG streaming for headless Pi video output — the browser's `<img>` tag natively renders `multipart/x-mixed-replace` JPEG streams.

### The meta-lesson

AI will help you build a confident, broken system if you give it a confident, broken hypothesis. The diagnostic script that exposed the Z-axis insight was me **forcing** the question with real data — the AI never suggested it, because I had never asked the right question.

---

## Topic 2 — Raspberry Pi Camera and GPIO Integration

### Why

The system runs entirely on-device — no cloud, no GPU. I needed to learn how to configure a Pi 5 for continuous AI inference, manage camera input, wire physical alerts, and enable remote access.

### What I learned

- **Pi 5 has a smaller CSI connector** than older Pi models. The Pi Camera Module 2 I started with needs a 15-to-22-pin adapter — I bought multiple adapters over a few weeks, none worked.
- **Debugging lesson**: with help from **Prof. Kenneth Ross** in his office, we systematically ruled out cables, then the Pi itself. The **Module 2 camera itself was the failing component**, not the cable. Swapped to a **Pi Camera Rev 1.3 (OV5647)** — plugs straight into the Pi 5 without an adapter; live feed was working the same day. When three "fixes" fail on one variable, *change the whole component*.
- **Ship on files before hardware arrives** — while waiting on (never-working) adapters, I fed phone-recorded video through the same `cv2.VideoCapture` path as the live camera. Half the pipeline was validated before real hardware worked.
- **gpiozero** makes the physical buzzer trivial (`Buzzer(17).on()` / `.off()`). The hard part isn't the hardware — it's the state machine *around* it (sustained 10 s bad → alert; sustained 3 s good → silence).
- **ZeroTier is not the public internet** — a ZeroTier IP is only reachable by devices on the same ZeroTier network. Learned this trying to share the demo URL during a Sprint 1 presentation.
- **Sensor tuning matters** — the Pi Camera Rev 1.3 (OV5647) behaves differently from the Module 2 (IMX219): slower auto-white-balance convergence and warmer color rendition under indoor light. "Both are Pi Cameras" is not the same as interchangeable.

---

## Key Lessons About Learning with AI

- **AI models are great "yes men."** Claude validated my original theft-detection project until I questioned it — then immediately agreed it was flawed and listed every problem. The flaws hadn't changed; only my framing had. Taught me to challenge AI feedback instead of taking it at face value.
- **AI is best for explaining *why* something works**, not just *how*. Understanding *why* MediaPipe skips the detector on subsequent frames explained the FPS curve — not a magic optimization, just a concrete architectural choice.
- **Always verify with data.** AI suggested X/Y metrics would work. A 20-line diagnostic script proved they were useless. The data — not the AI — drove the correct solution.

---

## AI Tools Used

- **Claude (Anthropic)** — primary. Explanations, debugging, architecture decisions, code generation, refactoring.
- **ChatGPT** — alternative perspectives on complex problems.
- **GitHub Copilot** — inline code completion.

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
Course: CSC 494 — IoT (Spring 2026), Northern Kentucky University
Project repository: [CSC-494_Project](https://github.com/AaryansNepal/CSC-494_Project)

**Last updated:** April 2026 — Sprint 2 final.
