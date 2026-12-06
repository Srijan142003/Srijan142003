<div align="center">

# Hi, I'm Srijan Kundu! 👋

**B.Tech in Computer Science & Engineering · KIIT Deemed to be University**  
*Pure-Rust ML Inference · Computer Vision · Agentic AI & Backend Systems*

<p align="center">
  <a href="https://www.linkedin.com/in/srijan-kundu-1355231a6/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/Srijan142003?tab=repositories">
    <img src="https://img.shields.io/badge/Explore_Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repos"/>
  </a>
  <img src="https://komarev.com/ghpvc/?username=Srijan142003&label=Profile%20Views&color=0e75b6&style=for-the-badge" alt="Profile Views" />
</p>

</div>

---

## 👨‍💻 About Me

- 🎓 **Computer Science & Engineering Graduate** from **KIIT Deemed to be University**, Bhubaneswar, India.
- ⚙️ Passionate about **Machine Learning**, **Computer Vision**, and **low-overhead systems programming**—bridging the gap between Python research models and zero-dependency native execution.
- 🚀 Experienced in building and deploying end-to-end AI applications across **healthcare** and **self-hosted containerized environments**.

---

## 🏆 Featured Engineering & Interactive Architecture

### 1. 🦀 End-to-End Rust 79-Class Handwriting & Math OCR Engine (`OCR-v06`)
> **From native CUDA GPU training in Burn 0.22 to a multi-word web & camera scanner—100% pure Rust, zero Python required.**

Architected a modular 3-crate Rust workspace (`ocr-core`, `ocr-train`, `ocr-app`) powered by the **Burn 0.22** deep learning framework, supporting **79 character classes** (`0-9`, `A-Z`, `a-z`, and 17 math/punctuation symbols) with unified training and inference parity.

<details>
<summary><b>🔍 Click to inspect the Burn 0.22 Training & Adaptive Vision Pipeline</b></summary>
<br>

- **Unified Pure-Rust Training (`ocr-train`):** Trained `OcrNet` (3-block Conv2d + BatchNorm + MaxPool + AdaptiveAvgPool2d + Dropout) on CUDA across **825,432 training samples** (EMNIST `byclass` + synthetic math/punctuation glyph augmentations) using AdamW, cosine annealing, and label smoothing, achieving **87.22% peak validation accuracy** across 79 classes and serializing weights via `BurnpackStore` (`ocr_v06_best.bpk`).
- **Adaptive Segmentation & Word Spacing (`ocr-core`):** Built integral-image adaptive thresholding for uneven paper lighting, 8-connected component labeling with vertical multi-part character merging (`?`, `!`, `i`, `j`, `:`, `;`), and per-line reading-order grouping with adaptive word-spacing detection.
- **Interactive Web & Camera Scanner (`ocr-app`):** Built a multi-threaded HTTP server hosting an HTML5 drawing canvas and live camera/photo upload scanner with per-character confidence diagnostics.

</details>

<p align="left">
  <a href="[https://github.com/Srijan142003/OCR-v06](https://github.com/Srijan142003/OCR-v06)">
    <img src="[https://img.shields.io/badge/View_Source-OCR--v06-orange?style=flat-square&logo=rust](https://img.shields.io/badge/View_Source-OCR--v06-orange?style=flat-square&logo=rust)" alt="OCR-v06"/>
  </a>
</p>

---

### 2. 🦀 Pure-Rust Zero-Dependency CRNN-BiGRU-CTC OCR Engine (`OCR-v05`)
> **From PyTorch sequence training to standalone native Rust execution—zero external crates required.**

Engineered an end-to-end optical character recognition engine and multi-threaded HTTP web scanner written strictly in Rust's standard library (`std`-only, Rust 2024 edition) capable of recognizing alphanumeric text, symbols, and math expressions without heavy ML runtime dependencies.

<details>
<summary><b>🔍 Click to inspect the CRNN-BiGRU-CTC & Pure-Rust Inference Pipeline</b></summary>
<br>

- **Sequence Recognition Architecture:** Trained a **CRNN + BiGRU + CTC** model in PyTorch across synthetic and EMNIST datasets, reaching **3.57% validation CER** (`0.1208` CTC loss).
- **BatchNorm-Fused Binary Export:** Folded BatchNorm parameters directly into Conv2D weights and exported a compact **6.58 MB** float32 binary (`model_weights.bin`) verified for numerical parity against NumPy/PyTorch.
- **Zero-Dependency Native Execution:** Implemented Conv2D, MaxPool, Bidirectional GRU gates, and greedy CTC decoding from scratch in Rust `std`, cutting CPU inference latency from ~1,917 ms to **~279 ms** (~6.9× speedup).
- **Raw Socket Web Scanner:** Built a multi-threaded `std::net::TcpListener` server serving an interactive HTML5 canvas and mobile camera capture interface over LAN.

</details>

<p align="left">
  <a href="[https://github.com/Srijan142003/OCR-v05](https://github.com/Srijan142003/OCR-v05)">
    <img src="[https://img.shields.io/badge/View_Source-OCR--v05-orange?style=flat-square&logo=rust](https://img.shields.io/badge/View_Source-OCR--v05-orange?style=flat-square&logo=rust)" alt="OCR-v05"/>
  </a>
</p>

---

### 3. 🔢 Pure-Rust Zero-Dependency CNN OCR Engine (`OCR-v04`)
> **From Python/Keras training to standalone native binary execution—zero external crates required.**

Engineered a complete multi-digit handwritten OCR inference engine and HTTP web scanner written strictly in Rust's standard library (`std`-only, Rust 2024 edition), eliminating heavy ML runtime dependencies.

<details>
<summary><b>🔍 Click to inspect the Pure-Rust Inference & Vision Pipeline</b></summary>
<br>

- **Custom Weight Serialization:** Exported trained TensorFlow/Keras CNN weights (`98.99%` MNIST validation accuracy) into a compact binary format (`model_weights.bin`) loaded natively in Rust.
- **From-Scratch Computer Vision:** Implemented grayscale conversion, **Otsu's thresholding** for adaptive binarization, and **8-connectivity connected-component labeling** to isolate multi-digit sequences from raw smartphone camera images.
- **28×28 Normalization:** Built aspect-ratio-preserving bounding-box extraction and bilinear/area resampling to match MNIST spatial distributions.
- **Raw Socket Web Scanner:** Built a multi-threaded `std::net::TcpListener` server serving an interactive HTML5 canvas and mobile camera upload interface over LAN/cloud.

</details>

<p align="left">
  <a href="[https://github.com/Srijan142003/OCR-v04](https://github.com/Srijan142003/OCR-v04)">
    <img src="[https://img.shields.io/badge/View_Source-OCR--v04-orange?style=flat-square&logo=rust](https://img.shields.io/badge/View_Source-OCR--v04-orange?style=flat-square&logo=rust)" alt="OCR-v04"/>
  </a>
  <a href="[https://github.com/Srijan142003/OCR-v03](https://github.com/Srijan142003/OCR-v03)">
    <img src="[https://img.shields.io/badge/Python_Prototype-OCR--v03-blue?style=flat-square&logo=python](https://img.shields.io/badge/Python_Prototype-OCR--v03-blue?style=flat-square&logo=python)" alt="OCR-v03"/>
  </a>
</p>

---

### 4. 🏥 Medical Prescription & Report OCR System
- Developed an **OpenCV + TensorFlow** document extraction and summarization pipeline designed to parse unstructured medical prescriptions and diagnostic reports.
- Integrated directly into a collaborative healthcare application to turn handwritten clinical notes into structured, searchable patient data.

![OCR Demo](https://github.com/user-attachments/assets/b04dd5e2-72f2-4b9d-9ca1-181191f24702)

---

## 🛠️ Tech Stack & Tooling

<details open>
<summary><b>⚡ Core Languages & Systems</b></summary>
<br>
<p align="left">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C"/>
  <img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=java&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Shell_Script-FFD500?style=flat-square&logo=gnu-bash&logoColor=black" alt="Shell Script"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
</p>
</details>

<details open>
<summary><b>🧠 Machine Learning & Computer Vision</b></summary>
<br>
<p align="left">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" alt="TensorFlow"/>
  <img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white" alt="Keras"/>
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=google-colab&logoColor=white" alt="Google Colab"/>
</p>
</details>

<details open>
<summary><b>🌐 Backend, Databases & Infrastructure</b></summary>
<br>
<p align="left">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask"/>
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Oracle-CC2927?style=flat-square&logo=oracle&logoColor=white" alt="Oracle Database"/>
  <img src="https://img.shields.io/badge/SAP_NetWeaver-0FAAFF?style=flat-square&logo=sap&logoColor=white" alt="SAP NetWeaver"/>
  <img src="https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white" alt="Podman"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx"/>
  <img src="https://img.shields.io/badge/Socket%20Programming-4EAA25?style=flat-square&logo=socket.io&logoColor=white" alt="Socket Programming"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
</p>
</details>

---

## 📊 GitHub Activity & Metrics

<div align="center">
  <img height="175em" src="./profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Profile Details"/>
</div>

<div align="center">
  <img height="175em" src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" alt="Top Languages by Repo"/>
  <img height="175em" src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" alt="Top Languages by Commit"/>
</div>

<div align="center">
  <img height="175em" src="./profile-summary-card-output/tokyonight/3-stats.svg" alt="Srijan's GitHub Stats"/>
  <img height="175em" src="./profile-summary-card-output/tokyonight/4-productive-time.svg" alt="Productive Time"/>
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=Srijan142003&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</div>

---

<div align="center">

> *"Building intelligent, low-overhead systems to bridge the gap between machine learning and real-world needs."*

</div>
