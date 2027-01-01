<div align="center">

# Yuvaraju Bondada

**AI/ML engineer working on satellite imagery, LLM inference and grounded AI apps**

Visakhapatnam, India · Founder of Akasha, post-quantum authentication for satellite links

[Portfolio](https://astroyuvinut.github.io/) · [LinkedIn](https://linkedin.com/in/yuvaraju-bondada-020667326) · [LeetCode](https://leetcode.com/u/astroyuvinut/) · [Email](mailto:yuvarajubondada111@gmail.com)

**Open to AI/ML, computer vision and satellite data internships**

</div>

---

## About

I'm a third-year B.Tech CSE (AI) student at KIET Kakinada, graduating in May 2028. My long-term goal is to work where AI meets space: satellite imagery, onboard intelligence and planetary exploration.

I like building things from the ground up, then measuring them honestly. I start with a simple baseline, test on data the model has never seen, and write down where it fails.

## Main Projects

### [CloudProof](https://github.com/astroyuvinut/cloudproof): water mapping that works through cloud

Floods happen when it is cloudy, and that is when optical satellites cannot see. CloudProof combines Sentinel-1 radar with Sentinel-2 optical images and measures how much radar helps as cloud cover rises.

| Water IoU, 90 test images | Clear sky | 50% cloud | Full cloud |
|---|---|---|---|
| Camera only | 0.84 | 0.71 | 0.00 |
| Radar only | 0.64 | 0.64 | 0.64 |
| **Both** | **0.84** | **0.79** | **0.67** |

- Trained 21 U-Net models, with three seeds for every setup.
- Having radar is not enough. The same model trained without clouds drops to 0.04 under full cloud.
- Tested on floods in Bolivia and India that were kept out of training. Under full cloud, a simple radar threshold still beats the models there, and the README explains why.

`PyTorch` `Rasterio` `ONNX` `Sentinel-1` `Sentinel-2`

### [minillm](https://github.com/astroyuvinut/minillm): an LLM inference engine from scratch

My own implementation of Qwen2.5-0.5B with a paged KV cache, continuous batching, prefix caching and an OpenAI-compatible streaming server. It runs on one 8 GB laptop GPU.

- **6,512 tokens per second** with 64 concurrent requests, 9.9x static batching on the same model code.
- INT8 weights go from 942 MB to 473 MB, and perplexity rises by only 0.2%.
- Greedy output matches Hugging Face token for token, including under batching and preemption.

`PyTorch` `Triton` `CUDA` `FastAPI`

## More Projects

| Project | What it does | Stack |
|---|---|---|
| **[ReelRAG](https://github.com/astroyuvinut/ReelRAG)** | Compares two videos and answers questions using only their transcripts, citing the source chunk behind each answer. | FastAPI, React, LangChain, Gemini, ChromaDB |
| **[Satellite Pass Predictor](https://github.com/astroyuvinut/astro--the-space-expo)** | Computes when a satellite will be overhead and visible from your coordinates, using live TLE data from Celestrak. | Python, Skyfield, NumPy, Streamlit |
| **[WarehouseOS](https://github.com/astroyuvinut/warehouseos)** | Scores orders, allocates scarce inventory and optimizes pick routes. Cuts walking distance 42% against a FIFO baseline on the seeded dataset, 62% at 200 orders. | Next.js, TypeScript, SQLite, SSE |
| **[BLEACH](https://github.com/astroyuvinut/BLEACH)** | Chat app that switches from Gemini to Groq on timeouts, rate limits and server errors. | React, Node, Express, Prisma, PostgreSQL |
| **[Space Explorer](https://github.com/astroyuvinut/space-explorer)** | Toolkit for orbit dynamics, astrophysics simulation and exoplanet habitability analysis. | Python, NumPy, SciPy |
| **[Gauss Elimination Simulator](https://github.com/astroyuvinut/gauss-elimination-simulator)** | Watch Gauss-Jordan row operations play out on three planes in 3D. | Python, Manim, Gradio |

## Open Source

**[MOSIP](https://github.com/mosip/registration)**, an open-source digital identity platform. Two pull requests with tests, under review:

- [#2455](https://github.com/mosip/registration/pull/2455): keeps the Kafka consumer polling and resumes paused partitions after a failed poll, record or commit.
- [#2453](https://github.com/mosip/registration/pull/2453): fixes an ActiveMQ health check that reported a healthy queue as down after the first call.

## Experience

- **Winter Intern, RCTS, IIIT Hyderabad** (Dec 2026 to Jan 2027). Building Stockcast, an early-warning system for blood shortages, on simulated data.
- **Junior Developer, C4GT K-Hub** (2026 to present). Deployed the College Engagement Dashboard end to end with React, Node.js and MongoDB.
- **AI/ML Engineering Intern, Sprintm** (2024 to 2025).
- Freelance developer on Fiverr, and competitive programmer.

## Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**AI/ML**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B6B?style=flat-square)

**Backend**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

**Frontend**  
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Data**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Tools**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## Currently

Building **Akasha**, early-stage research on post-quantum authentication for bandwidth-limited satellite links.

## Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=githubpages&logoColor=white)](https://astroyuvinut.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/yuvaraju-bondada-020667326)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:yuvarajubondada111@gmail.com)
