<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ozra-lockup-dark.svg">
    <img src="assets/ozra-lockup-light.svg" alt="Ozra" width="300">
  </picture>
</p>

<p align="center">
  <b>A personal AI assistant: a native Mac app whose "brain" runs for free on Kaggle GPUs.</b><br>
  Chat · vision · image generation, with no paid API and no cloud bill
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tauri_2-24C8DB?logo=tauri&logoColor=white" alt="Tauri 2">
  <img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/llama.cpp-111" alt="llama.cpp">
  <img src="https://img.shields.io/badge/Kaggle-2%C3%97_T4_(free)-20BEFF?logo=kaggle&logoColor=white" alt="Kaggle 2x T4">
  <img src="https://img.shields.io/badge/Source-private-555" alt="Source code is private">
</p>

> **This is a showcase repository.** The source code is private. This page shows what the project does and how it is built.

## The idea

Running a capable LLM and an image model needs a GPU. Instead of paying for an API, Ozra uses the **two free Tesla T4 GPUs** in a Kaggle notebook as its server, and a small, fast **native macOS app** as its face. A secure tunnel connects the two.

## Features

- **Chat** with an open-weight LLM (4-bit GGUF, served by llama.cpp across both GPUs): streaming replies, adjustable thinking depth and visible reasoning.
- **Vision:** attach, paste or drag in images and ask questions about them.
- **Image generation** with SDXL: live progress, 1–4 images, sizes and seeds, "Improve prompt" (the LLM rewrites your idea), a gallery and save to disk.
- **Private by default:** chats and images are stored only on your Mac (IndexedDB inside the app).
- **One-paste setup:** the notebook prints a connection code; paste it into the app's Settings and the status chips turn green.
- **Keyboard first:** Enter to send, Esc to stop, ⌘N for a new chat, `/image …` to switch to image mode.

## Architecture

<img src="assets/architecture.svg" alt="Ozra architecture: Mac app, Cloudflare tunnel, FastAPI gateway on Kaggle, llama.cpp LLM server and SDXL" width="100%">

| Part | What it does |
|---|---|
| **Ozra app** (Tauri 2, Rust, React, TypeScript) | Native macOS window, chat and image UI, local storage, settings |
| **Cloudflare quick tunnel** | Gives the Kaggle notebook a temporary HTTPS address; restarts itself if it drops |
| **Gateway** (FastAPI) | API-key authentication, OpenAI-compatible `/v1/chat/completions` (streaming), image job queue, health and GPU memory |
| **llama-server** (llama.cpp) | The LLM, split across both T4s (`TENSOR_SPLIT` keeps GPU 0 light for SDXL) |
| **SDXL** (diffusers) | Image generation on GPU 0 with CPU offload |

### Engineering problems I solved

- **Fitting two models on two 16 GB GPUs:** the LLM is split unevenly across the GPUs so SDXL still fits on GPU 0, with CPU offload as a fallback.
- **Tunnel time limits:** Cloudflare quick tunnels cut any single request after about 100 seconds, so image generation runs as background jobs that the app polls for progress.
- **Free-tier sessions:** the tunnel address changes every session, so the notebook encodes it with the API key into a single connection code, and a keep-alive step restarts the tunnel when it drops.
- **OpenAI-compatible API:** other tools can use the same server, not only the Ozra app.

## Tech stack

| Area | Tools |
|---|---|
| Desktop app | Tauri 2, Rust, React, TypeScript, Vite, IndexedDB |
| Server | Python, FastAPI, llama.cpp (`llama-server`), Hugging Face diffusers (SDXL) |
| Infrastructure | Kaggle notebook (2× Tesla T4), Cloudflare quick tunnel |

## About the source code

The code is kept private. I'm happy to walk through it in an interview. Reach me through my GitHub profile: [@rohandesilvaa](https://github.com/rohandesilvaa).
