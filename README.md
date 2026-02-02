# Aaryans Nepal - Learning with AI

Documentation of my learning journey with AI assistance for IoT development during Spring 2026.

## Overview

This repository tracks my self-directed learning with AI assistance (primarily Claude) as I develop the IoT Theft Detection System project. I am learning two domains:
1. **Software Domain**: Python Computer Vision (OpenCV & Mediapipe)
2. **Hardware Domain**: Raspberry Pi Camera & GPIO Integration

The goal is to demonstrate that software engineers are forever learners, and AI can be a powerful tool for acquiring new technical skills efficiently.

---

## Learning Topic 1: Python Computer Vision (OpenCV & Mediapipe)

### Why I Need to Learn This

**Project Requirement**: My IoT Theft Detection System needs to:
- Capture video frames from a Raspberry Pi camera in real time
- Run pose estimation to detect people and extract body landmarks
- Calculate distances between hand and hip/pocket landmarks
- Flag suspicious concealment events based on spatial thresholds
- Save annotated screenshots when events are detected

**Personal Gap**: I have basic Python experience but limited exposure to computer vision libraries. Working with video streams, landmark detection, and real-time image processing are new skills I need to develop.

**Career Relevance**: Computer vision is one of the fastest-growing areas in software engineering, with applications across IoT, robotics, healthcare, and security. Learning OpenCV and Mediapipe provides a strong foundation for building intelligent visual systems.

### What I Will Learn

**Core Concepts**:
1. OpenCV fundamentals (image capture, display, drawing, saving)
2. Video stream handling and frame processing pipelines
3. Mediapipe Pose landmark detection and extraction
4. Coordinate geometry for distance calculations between landmarks
5. Threshold-based event detection logic
6. Image annotation and visualization
7. Performance optimization for resource-constrained devices

**Specific Technologies**:
- OpenCV (cv2) for camera capture and image manipulation
- Mediapipe Pose for body landmark detection
- NumPy for coordinate math
- Python threading for concurrent video processing

**Deliverables**:
- Working pose detection pipeline on Raspberry Pi 5
- Hand-to-hip distance tracking module
- Concealment event detector with configurable thresholds
- Annotated screenshot capture on event detection

### How I Will Learn It with AI

**Learning Strategy**:

1. **Conceptual Understanding** (Weeks 1-2)
   - Ask Claude to explain how Mediapipe Pose works internally
   - Understand the 33 body landmarks and their coordinate system
   - Learn OpenCV video capture and frame processing basics
   - Compare pose estimation approaches (Mediapipe vs OpenPose vs YOLO-Pose)

2. **Hands-On Development** (Weeks 3-6)
   - Use AI to help write the pose estimation wrapper
   - Get help debugging camera capture issues on Pi
   - Ask for code examples for distance calculations
   - Request optimization tips for running at 8+ fps on Pi 5

3. **Problem Solving** (Weeks 7-10)
   - Debug false positive detection issues
   - Optimize frame processing pipeline
   - Implement cool-down and filtering logic
   - Handle edge cases (multiple people, partial occlusion)

4. **Code Review & Optimization** (Weeks 11-12)
   - Ask AI to review detection logic for improvements
   - Learn profiling techniques for Python on Pi
   - Optimize memory usage for continuous operation
   - Refactor code for maintainability

**AI Interaction Examples**:
- "Explain how Mediapipe Pose landmarks map to body parts"
- "How do I capture frames from Pi Camera Module 3 using OpenCV?"
- "What's the best way to calculate hand-to-hip distance from pose landmarks?"
- "Why is my Mediapipe detection running slowly on Pi 5? How can I optimize it?"
- "Review my concealment detection logic and suggest improvements"

**Progress Tracking**:
- Weekly journal entries documenting what I learned
- Code snippets with AI explanations
- FPS benchmarks showing optimization progress
- Screenshots of working detection pipeline

---

## Learning Topic 2: Raspberry Pi Camera & GPIO Integration

### Why I Need to Learn This

**Project Requirement**: My IoT Theft Detection System runs entirely on a Raspberry Pi 5 and needs:
- Pi Camera Module 3 configured and streaming video
- Proper camera interface setup and troubleshooting
- Understanding of Pi 5 hardware capabilities and thermal limits
- GPIO for potential future add-ons (LED indicators, buzzer alerts)
- System configuration for headless operation

**Technical Challenge**: The Raspberry Pi 5 is a new platform with different camera stack (libcamera vs legacy raspicam). Setting up the camera, managing thermals during continuous CV processing, and configuring the system for reliable unattended operation requires hardware knowledge I haven't worked with before.

**Learning Gap**: While I understand basic programming, I have limited experience with:
- Single board computer setup and configuration
- Camera interfaces (CSI, libcamera stack)
- Linux system administration for embedded devices
- Thermal management during continuous workloads
- GPIO programming for hardware peripherals

### What I Will Learn

**Hardware Integration**:
1. Raspberry Pi 5 initial setup and OS configuration
2. Pi Camera Module 3 installation and libcamera setup
3. Camera streaming configuration (resolution, FPS, exposure)
4. Thermal monitoring and management during CV workloads
5. GPIO basics for LED indicators and buzzer alerts

**System Administration**:
1. Headless Pi setup (SSH, VNC)
2. systemd service configuration for auto-start
3. Log management and system monitoring
4. Network configuration for remote access
5. Backup and recovery procedures

**Specific Skills**:
- Using `libcamera` and `picamera2` Python library
- Reading Pi system metrics (CPU temp, memory, clock speed)
- Writing systemd service files
- GPIO programming with `gpiozero` or `RPi.GPIO`
- Remote development with VS Code SSH

**Deliverables**:
- Fully configured Pi 5 running detection system
- Camera streaming at target resolution and FPS
- System auto-starts on boot as a service
- Optional GPIO indicators for alert status
- Hardware setup documentation

### How I Will Learn It with AI

**Learning Strategy**:

1. **Initial Setup** (Weeks 1-2)
   - Ask Claude for step-by-step Pi 5 setup guidance
   - Learn about the new libcamera stack vs legacy
   - Understand Pi 5 hardware specs and capabilities
   - Configure development environment (SSH, VS Code Remote)

2. **Camera Integration** (Weeks 3-4)
   - Get help configuring Pi Camera Module 3
   - Debug camera connection and streaming issues
   - Learn picamera2 library API
   - Optimize camera settings for CV workloads

3. **System Configuration** (Weeks 5-7)
   - Set up systemd service for auto-start
   - Implement thermal monitoring
   - Configure remote access and monitoring
   - Set up log rotation and storage management

4. **GPIO & Peripherals** (Weeks 8-10)
   - Learn GPIO pin layout and capabilities
   - Implement LED status indicator
   - Add optional buzzer for local alerts
   - Integrate hardware indicators with detection pipeline

5. **Hardening & Documentation** (Weeks 11-12)
   - Optimize for continuous 8+ hour operation
   - Document full hardware setup process
   - Create troubleshooting guide
   - Test recovery from power failures

**AI Interaction Examples**:
- "How do I set up Pi Camera Module 3 on Raspberry Pi 5 with libcamera?"
- "Why is my Pi 5 throttling during Mediapipe processing? How do I manage thermals?"
- "Show me how to create a systemd service to auto-start my Python script"
- "How do I use GPIO to control an LED indicator on Pi 5?"
- "What's the best way to monitor Pi 5 system health from Python?"

**Progress Tracking**:
- Hardware setup logs (what worked, what didn't)
- System performance metrics over time
- GPIO project photos and wiring diagrams
- Configuration files with annotations
- Troubleshooting notes for common issues

---

## Weekly Learning Log

### Week 1: [Date]
**Topics Covered**:
- [What I learned]

**AI Interactions**:
- [Key questions asked and insights gained]

**Challenges**:
- [Problems encountered and how I solved them]

**Code Examples**:
```
[Code snippets with explanations]
```

**Next Steps**:
- [What I plan to learn next week]

---

### Week 2: [Date]
[To be filled]

---

## AI Tools Used

**Primary AI Assistant**:
- **Claude (Anthropic)**: Main learning companion for explanations, code generation, debugging, and concept clarification

**Secondary Tools**:
- ChatGPT: Alternative perspectives on complex problems
- GitHub Copilot: Code completion and suggestions
- Perplexity AI: Research and documentation lookups

---

## Learning Outcomes Assessment

### Python Computer Vision (OpenCV & Mediapipe)
**Before**:
- [ ] Understanding of OpenCV video capture
- [ ] Knowledge of pose estimation concepts
- [ ] Experience with real-time image processing
- [ ] Ability to implement distance-based detection
- [ ] Skills in CV performance optimization

**After** (To be assessed at end of semester):
- [ ] Built working pose detection pipeline on Pi 5
- [ ] Implemented real-time concealment detection
- [ ] Achieved 8+ fps with Mediapipe on Pi 5
- [ ] Optimized pipeline for continuous operation
- [ ] Created configurable threshold-based alerting

### Raspberry Pi Camera & GPIO Integration
**Before**:
- [ ] Understanding of Raspberry Pi hardware
- [ ] Knowledge of libcamera and Pi Camera setup
- [ ] Experience with GPIO programming
- [ ] Skills in Linux system administration
- [ ] Ability to configure headless embedded systems

**After** (To be assessed at end of semester):
- [ ] Configured Pi 5 with camera for CV workload
- [ ] Implemented systemd auto-start service
- [ ] Managed thermals during continuous processing
- [ ] Added GPIO indicators for system status
- [ ] Created complete hardware setup documentation

---

## Resources & References

### Python Computer Vision
- OpenCV Documentation: https://docs.opencv.org/
- Mediapipe Pose Guide: https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker
- Mediapipe Python API: https://pypi.org/project/mediapipe/
- Real Python OpenCV Tutorial: https://realpython.com/tutorials/opencv/

### Raspberry Pi & Hardware
- Raspberry Pi 5 Documentation: https://www.raspberrypi.com/documentation/
- Picamera2 Library: https://github.com/raspberrypi/picamera2
- GPIO Zero Documentation: https://gpiozero.readthedocs.io/
- Raspberry Pi Camera Guide: https://www.raspberrypi.com/documentation/accessories/camera.html

---

## Reflection & Insights

### What Worked Well
[To be filled at end of semester]

### What Was Challenging
[To be filled at end of semester]

### How AI Helped My Learning
[To be filled at end of semester]

### Advice for Future Learners
[To be filled at end of semester]

---

## Author

**Aaryans Nepal**
- GitHub: [@AaryansNepal](https://github.com/AaryansNepal)
- Course: CSC 494 - IoT (Spring 2026)
- Institution: Northern Kentucky University
- Project Repository: [CSC-494_Project](https://github.com/AaryansNepal/CSC-494_Project)

---

**Last Updated**: February 2, 2026
