# Govind Kumar

**AI/ML Developer at Metro Infrasys Private Limited** · Delhi, India

I build edge-optimized computer vision systems for Intelligent Transportation
Systems. The models I work on run on roadside hardware watching live highway and
toll-plaza cameras, which means the interesting problems are rarely about
accuracy alone — they are about holding accuracy inside a fixed frame budget, on
a device with no GPU, over a stream that must not drop.

🌐 **[govindrajoria.github.io](https://govindrajoria.github.io)**

---

### What I work on

| System | What it does |
|---|---|
| **ATCC** | Automatic Traffic Counter & Classifier — vehicle counting and classification across multi-camera deployments |
| **VIDS** | Video Incident Detection — stalled vehicles, stopped traffic and stop-event triggers on live feeds |
| **ANPR** | Automatic Number Plate Recognition for toll and enforcement |
| **AVC** | Automatic Vehicle Classification by axle count and profile for automated tolling |

Recent work: a phased dual-model ATCC pipeline that separates vehicle
localization from a centralized classification service to raise multi-camera
throughput; VIDS on OpenVINO for edge deployment; and multi-threaded RTSP
ingestion with automated probing and reconnection holding **99.9% stream
uptime**. Earlier, quantization and pruning work took YOLO-based models to
**90.8% classification accuracy at 25 FPS**.

---

### Tech

**Languages** — Python, C++, TypeScript, Kotlin, SQL
**Vision & ML** — PyTorch, TensorFlow, TensorFlow Lite, OpenCV, YOLO (v8/v11), SSD MobileNet, scikit-learn
**Edge optimization** — OpenVINO, TensorRT, quantization, pruning, IR export
**LLM systems** — Ollama, LangGraph, ReAct tool loops, hybrid graph/vector retrieval, Chroma, Kùzu
**Backend & web** — Node.js, Express, FastAPI, Flask, React, Vite, Drizzle ORM
**Data** — PostgreSQL, MySQL, SQLite
**Delivery** — Docker, GitHub Actions, pytest, Vitest

---

### Publication

**Mobile Real-Time Object Detection with SSD MobileNet**
*International Journal of Scientific Research in Engineering and Management (IJSREM)*, 2025
DOI: [10.55041/IJSREM47895](https://doi.org/10.55041/IJSREM47895) ·
[Read it](https://ijsrem.com/download/mobile-real-time-object-detection-with-ssd-mobilenet)

Analysis of resource-constrained deployment bottlenecks, optimizing SSD
MobileNet for high-speed inference on mobile devices.

---

### Projects

- **[pipeline-sentry](https://github.com/GovindRajoria/pipeline-sentry)** — a
  static-analysis and triage system for ML codebases. AST-aligned chunking into
  a Kùzu graph plus a Chroma vector store, hybrid graph/vector retrieval, and a
  LangGraph agent layer with human-in-the-loop review. Its evaluation harness
  publishes what it measured rather than what would look best: local triage on
  `llama3.1:8b` made the static-analysis output *worse*, and the write-up says
  so.
- **[FRIDAY](https://github.com/GovindRajoria/friday-assistant)** — a local-first
  voice assistant running a ReAct reasoning loop over Llama 3.1, chaining tools
  autonomously. Speech recognition, reasoning and synthesis all on-device.
- **[Real-Time Object Detection (Android)](https://github.com/GovindRajoria/Real-Time-Object-Detection-Android-Application)** —
  SSD MobileNet against a live Camera2 stream, CPU-only. Reference
  implementation for the paper above.
- **[Face Recognition System](https://github.com/GovindRajoria/face-recognition-system)** —
  CPU-only real-time recognition: Haar cascade detection plus LBPH, in a
  capture → train → recognise pipeline that needs no GPU.
- **[E-Commerce](https://github.com/GovindRajoria/E-Commerce)** — full-stack
  storefront: React and TypeScript over Express and Drizzle ORM with a shared
  schema module, and portable email/password auth over bcrypt with sessions in
  Postgres.

All five run CI on every push, and the gates are real rather than smoke tests:
pipeline-sentry runs its static analysis **inside the container image it builds**
and fails unless it finds all eleven planted defects with none in the clean
fixture; the Android app assembles its APK from a clean checkout; FRIDAY
validates that no two skills claim the same name, which its plugin registry
would otherwise resolve silently.

Four carry a `docs/DESIGN.md` covering the decisions and their trade-offs.
pipeline-sentry's equivalents are its `DEPLOYMENT.md` and the published
evaluation.

---

### Education

**B.Tech, Artificial Intelligence & Data Science** — University School of
Automation & Robotics, GGSIPU Delhi (2021–2025) · GPA 8.25/10

---

### Reach me

[govindrajoria97@gmail.com](mailto:govindrajoria97@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/govind-rajoria)
