# Multilingual Automatic Speech Recognition (ASR) - Wave2Vec-and-Hugging-Face

<p align="center">
<img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/PyTorch-DeepLearning-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/Wav2Vec2-ASR_Model-FF6F00?style=for-the-badge" />
<img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Gradio-ML_UI-F97316?style=for-the-badge" />
<img src="https://img.shields.io/badge/Librosa-DSP-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/HuggingFace-Spaces-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/React-Landing_Page-61DAFB?style=for-the-badge&logo=react&logoColor=white" />
<img src="https://img.shields.io/badge/Vercel-Frontend-000000?style=for-the-badge&logo=vercel" />
<img src="https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

<p align="center">
<img src="https://img.shields.io/badge/Automatic-Speech%20Recognition-success?style=flat-square" />
<img src="https://img.shields.io/badge/Deep-Learning-blue?style=flat-square" />
<img src="https://img.shields.io/badge/Production-Ready-orange?style=flat-square" />
<img src="https://img.shields.io/badge/ML-Ops-purple?style=flat-square" />
<img src="https://img.shields.io/badge/REST-API-red?style=flat-square" />
<img src="https://img.shields.io/badge/CI/CD-brightgreen?style=flat-square" />
<img src="https://img.shields.io/badge/Signal-Processing-yellow?style=flat-square" />
</p>


Transform Raw Audio into Accurate, Searchable, and Actionable Text Using State-of-the-Art Deep Learning.

🔗 Live Application: https://multilingual-asr.vercel.app

Multilingual ASR is a production-ready Automatic Speech Recognition platform that converts unstructured speech into human-readable text using advanced Deep Learning techniques.

The system combines Digital Signal Processing (DSP), self-supervised speech representation learning, neural network inference, and modern API architecture to create a complete speech-to-text solution deployable in real-world environments.

Rather than serving as a standalone machine learning experiment, this project demonstrates how large-scale AI models can be integrated into scalable software systems with automated deployment pipelines, modern web interfaces, and production-grade inference workflows.

⸻

🌟 Why This Project?

Speech remains one of the most natural forms of communication, yet converting spoken language into accurate text is an extremely challenging engineering problem.

Factors such as:

* Background noise
* Microphone quality variations
* Different accents
* Speech speed variations
* Recording inconsistencies

can significantly impact transcription accuracy.

This project addresses these challenges through a sophisticated Deep Learning pipeline powered by Facebook’s Wav2Vec 2.0 architecture.

Key Benefits:

✅ Converts raw audio into text automatically

✅ Handles multiple audio formats

✅ Uses state-of-the-art speech representations

✅ Provides downloadable transcription history

✅ Supports production deployment workflows

✅ Demonstrates AI model serving at scale

⸻

🚀 Core Platform Highlights

🎙️ Advanced Speech Recognition Engine

* Wav2Vec 2.0 Large architecture
* Self-supervised speech representation learning
* CTC-based sequence decoding
* High-quality transcription generation
* Optimized inference pipeline

📊 Digital Signal Processing Pipeline

* Audio ingestion via Librosa
* Automatic resampling to 16kHz
* Signal normalization
* Preprocessing for neural inference
* Consistent model-ready input generation

⚡ Production-Ready Inference Architecture

* FastAPI-powered backend services
* Lazy-loaded model initialization
* Optimized memory utilization
* Low server startup times
* Scalable API design

📂 Persistent History Management

* Local JSON transcript persistence
* Downloadable TXT exports
* CSV history generation
* Historical transcription tracking

☁️ Modern Cloud Deployment

* Hugging Face Spaces deployment
* Vercel landing page hosting
* GitHub Actions CI/CD automation
* Continuous deployment workflow

⸻

🛠 Technology Stack

Frontend Engineering

React + Vite

Modern landing page architecture providing a responsive and fast user experience.

Responsive Design

Optimized user interface designed for showcasing AI capabilities and platform workflows.

⸻

Backend Engineering

FastAPI

High-performance Python API framework powering inference requests and application services.

Uvicorn

ASGI server providing lightweight and efficient API execution.

Gradio

Interactive machine learning interface enabling audio uploads and live transcription generation.

⸻

Artificial Intelligence & Deep Learning

Facebook Wav2Vec 2.0

The core speech recognition architecture powering transcription generation.

Model Used:

facebook/wav2vec2-large-960h-lv60-self

Key Capabilities:

* Self-supervised learning
* Robust speech feature extraction
* End-to-end speech recognition
* Large-scale pretrained representations

PyTorch

Deep Learning framework responsible for model loading, tensor operations, and inference execution.

⸻

Audio Processing & NLP

Librosa

Used for:

* Audio loading
* Resampling
* Signal preprocessing
* Feature preparation

LangDetect

Provides automatic language identification support.

⸻

DevOps & Deployment

GitHub Actions

Automated deployment pipeline that synchronizes application updates directly to Hugging Face Spaces.

Hugging Face Spaces

Hosts the machine learning application and inference environment.

Vercel

Hosts the React-based landing page and project showcase website.

⸻

🔄 End-to-End Workflow

1️⃣ Audio Upload

Users upload audio files in supported formats such as:

* MP3
* WAV

The application validates and prepares the audio for processing.

⸻

2️⃣ Audio Processing

The DSP pipeline:

* Loads audio via Librosa
* Resamples audio to 16kHz
* Normalizes waveform values
* Prepares tensors for neural inference

⸻

3️⃣ Deep Learning Inference

The processed waveform is passed into:

facebook/wav2vec2-large-960h-lv60-self

The model generates probability distributions over character sequences using learned speech representations.

⸻

4️⃣ CTC Decoding

Connectionist Temporal Classification (CTC) decoding converts raw model outputs into the most probable text sequence.

⸻

5️⃣ Output Generation

The final transcript is:

* Displayed to the user
* Stored in JSON history
* Downloadable as TXT
* Exportable as CSV

Result: Raw speech is transformed into structured and searchable text within seconds.

⸻

🧠 Key Engineering Decisions

Self-Supervised Learning with Wav2Vec 2.0

Traditional ASR systems require massive labeled datasets.

Wav2Vec 2.0 learns directly from unlabeled speech by masking portions of audio and predicting missing information, enabling highly accurate speech representations with significantly reduced labeling requirements.

⸻

Apple Silicon Compatibility Solution

During development on Apple Silicon hardware, model inference stalled due to unsupported CTC operations in PyTorch’s MPS backend.

Solution:

* Hardware-aware execution strategy
* CPU-forced inference fallback
* Improved application stability
* Consistent cross-platform behavior

⸻

Lazy Loading Architecture

Loading a 1.26GB model during application startup creates unacceptable boot delays.

Solution:

* Deferred model initialization
* Model loads only when first required
* Startup time remains under one second
* Improved deployment reliability

⸻

Unified Server Design

Instead of maintaining separate services:

* FastAPI handles APIs
* Gradio handles user interaction

Both systems are mounted into a single application instance.

Benefits:

* Reduced infrastructure complexity
* Simplified deployment
* Lower operational overhead
* Easier maintenance

⸻

Automated CI/CD Workflow

Dual deployment pipelines ensure continuous delivery.

ML Backend:

* GitHub Actions
* Hugging Face Spaces

Frontend:

* GitHub Repository
* Vercel Auto Deployment

Every push automatically updates production environments.

⸻

🎨 User Experience Highlights

A modern AI-focused user experience was engineered to make advanced speech recognition accessible to non-technical users.

Highlights:

* Drag-and-drop audio uploads
* Interactive Gradio interface
* Instant transcription generation
* Downloadable outputs
* Historical transcript management
* Responsive landing page design
* Simplified workflow visualization

The result is a streamlined experience that bridges advanced machine learning with practical usability.

⸻

📸 Platform Preview

1. Landing Page
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/f9efc54e-e00c-4b47-92f0-08f4929666f7" />

2. Working Flow of Project
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/c40bb585-0fb6-4358-a834-841f690db609" />

3. Tools and Technologies Used
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/4992ecc4-93d3-45c1-9501-b93a20b21fc2" />

4. Gradio Interface for Transcription
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/923b4f41-c0f8-424b-b07d-1e05280118a1" />

5. Audio Transcription
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/c805ce97-0f07-4148-a647-ea1af1349f40" />

6. Transcription History
<img width="2560" height="1600" alt="image" src="https://github.com/user-attachments/assets/5a24d3cd-9d5a-4909-8c19-b3e3c742d89e" />

⸻

💡 Key Engineering Concepts Demonstrated

* Automatic Speech Recognition (ASR)
* Deep Learning Model Serving
* Self-Supervised Learning
* Digital Signal Processing (DSP)
* PyTorch Inference Pipelines
* FastAPI Backend Development
* Gradio Application Development
* CI/CD Automation
* Hugging Face Deployment
* REST API Architecture
* Model Optimization Strategies
* Lazy Loading Design Patterns
* Production AI Infrastructure
* Full-Stack AI Application Development
