<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1000&color=58A6FF&center=true&vCenter=true&width=750&lines=Hi,+I'm+Rudraksh+Garg+%F0%9F%91%8B;AI+%2F+ML+Engineer+%7C+Backend+%7C+GenAI;RAG+%E2%80%A2+Speech+AI+%E2%80%A2+Forecasting;I+ship+things+that+actually+run+live" alt="Typing SVG" />

<br/>

<a href="https://rudraksh-codes-ai.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-rudraksh--codes--ai-58A6FF?logo=netlify&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/rudraksh-garg-614b68323/"><img src="https://img.shields.io/badge/LinkedIn-Rudraksh_Garg-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:rudrakshgarg.ai@gmail.com"><img src="https://img.shields.io/badge/Email-rudrakshgarg.ai@gmail.com-EA4335?logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://huggingface.co/RudraKsh-00"><img src="https://img.shields.io/badge/HuggingFace-RudraKsh--00-FFD21E?logo=huggingface&logoColor=black" alt="HuggingFace" /></a>

<br/>

<img src="https://komarev.com/ghpvc/?username=RudraKsh0091&label=Profile%20Views&color=58a6ff&style=flat" alt="Profile Views" />

</div>

---

## 🙋‍♂️ About Me

I'm a **B.Tech CSE student at IIIT Una** and an **AI/ML Intern** who builds intelligent systems end to end: model training, backend APIs and cloud deployment.

- 🥈 **Silver Medal**: 2nd highest CGPA in my batch
- 🧠 Building **RAG systems**, **speech AI** and **time-series forecasting** apps
- 🏢 Previously: **AI/ML Intern at Vrittify AI** (multilingual RAG for SCERT textbooks)
- 🦀 Ported Python's `natsort` to **Rust** with PyO3 bindings, published on **PyPI** as `r2dnsort`
- 💬 Ask me about **RAG, FastAPI, model deployment, HuggingFace Spaces, Rust + Python interop**
- ⚡ Fun fact: a project isn't done for me until it runs live, not just in a notebook

---

## 💼 Experience

### 🏢 AI/ML Intern, Vrittify AI
*Aug 2026 – Nov 2026*

- Restored **SCERT textbook-grounded RAG** across Classes 6–10 (**13,886 chunks**) by fixing subject-routing failures and tuning **BM25, CrossEncoder reranking**, query filtering and multilingual fallbacks.
- Cut voice-tutor prompt size by **48%** (3,862 → 2,000 chars), freeing 1,400+ chars for history and RAG context; added follow-up classification and deterministic arithmetic validation.
- Evaluated multilingual RAG with **DeepEval**: **0.87 contextual recall** and **0.98 contextual precision** on 20 cases; wrote 2 regression suites with **79/79 tests passing**.
- Debugged **FastAPI** endpoint failures and Ollama evaluation timeouts; integrated retrieval into chat and streaming workflows across 16 AI engine files (+718 / −331 lines).

---

## 🚀 Featured Projects

### 📺 [TLDW AI: RAG-based YouTube Q&A Extension](https://github.com/RudraKsh0091/TLDW-AI)
*Jul 2026* · [GitHub](https://github.com/RudraKsh0091/TLDW-AI) · [Live Extension](https://microsoftedge.microsoft.com/addons/detail/tldw-ai/cgekoemphggiioafoilmpohiobnakllm?hl=en-US)

Ask questions about any YouTube video. End-to-end RAG pipeline: transcript extraction → embeddings → **MMR retrieval** → **ChromaDB** → **Gemini** generation.
- Modular **FastAPI** backend (chunking, per-video vector indexing, grounded QA); indexes a 54-minute video in ~2.5–3 min at ~1.5–2.5 MB per video
- **~3–4s query latency**, with 3 auto-generated follow-up questions per response
- Containerized with **Docker**, deployed on **Railway** via REST APIs

`Python` `FastAPI` `ChromaDB` `Gemini` `RAG` `Docker` `Railway`

### 🎙️ [Zero-Shot Voice Cloning System](https://github.com/RudraKsh0091/voice-cloning-system)
*Jun 2026* · [GitHub](https://github.com/RudraKsh0091/voice-cloning-system) · [Live Demo](https://huggingface.co/spaces/RudraKsh-00/voice-cloning-system)

Clones a voice from just **6–10 seconds** of reference audio using **ECAPA-TDNN** speaker embeddings and **XTTS-v2**.
- Dockerized **Gradio** app on **HuggingFace Spaces**; resolved SpeechBrain–Coqui TTS dependency conflicts
- **60–85% speaker similarity** across tester runs (~40–50% on acoustically similar voices)

`Python` `PyTorch` `SpeechBrain` `XTTS-v2` `Gradio` `Docker`

### ⚡ [PowerForecast India: Electricity Demand Forecasting](https://github.com/RudraKsh0091/Electric-Power-Demand-Forecast---India)
*Apr 2026* · [GitHub](https://github.com/RudraKsh0091/Electric-Power-Demand-Forecast---India) · [Live Demo](https://electric-power-forecast.onrender.com)

State-level demand forecasting for the Indian grid.
- Built a **37,000+ row** time-series dataset from GRID India (**32 States/UTs, 2023–2026**); engineered lag, rolling and calendar features
- **MAE 210.45 / RMSE 463.15** on held-out data
- Real-time **Flask** app on **Render** with live weather API integration

`Python` `Pandas` `XGBoost` `Flask` `Time Series` `Render`

### 👗 [StyleScan: Fashion Product Classifier](https://github.com/RudraKsh0091/fashion-product-classifier)
[GitHub](https://github.com/RudraKsh0091/fashion-product-classifier) · [Live Demo](https://stylescan.onrender.com/)

CNN classifier built on **MobileNetV2** with two-phase fine-tuning on a ~44k image dataset (40 classes, ~91.5% validation accuracy), served through a **Flask** web app.

`Python` `TensorFlow` `Keras` `Transfer Learning` `Flask`

---

## 🛠️ Tech Stack

**Languages**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white" alt="C++" />
<img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black" alt="C" />
<img src="https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/SQL-4479A1?logo=mysql&logoColor=white" alt="SQL" />

**GenAI & RAG**
<br/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white" alt="LangChain" />
<img src="https://img.shields.io/badge/ChromaDB-FF6446?logoColor=white" alt="ChromaDB" />
<img src="https://img.shields.io/badge/HuggingFace-FFD21E?logo=huggingface&logoColor=black" alt="HuggingFace" />
<img src="https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white" alt="Gemini" />

**Deep Learning & ML**
<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white" alt="TensorFlow" />
<img src="https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white" alt="Keras" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn" />
<img src="https://img.shields.io/badge/XGBoost-017CEE?logoColor=white" alt="XGBoost" />

**Data**
<br/>
<img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy" />
<img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white" alt="Pandas" />
<img src="https://img.shields.io/badge/Matplotlib-11557C?logoColor=white" alt="Matplotlib" />

**Backend & Cloud**
<br/>
<img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white" alt="Flask" />
<img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/Railway-0B0D0E?logo=railway&logoColor=white" alt="Railway" />
<img src="https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=black" alt="Render" />

**Tools & Databases**
<br/>
<img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white" alt="GitHub" />
<img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter" />
<img src="https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white" alt="Colab" />
<img src="https://img.shields.io/badge/VS_Code-007ACC?logo=visualstudiocode&logoColor=white" alt="VS Code" />

**Core CS:** `Data Structures & Algorithms` · `DBMS` · `Operating Systems` · `OOP` · `Compiler Design`

---

## 🎯 Interests

`RAG & LLM Apps` · `Speech & Audio AI` · `Computer Vision` · `Time-Series Forecasting` · `Model Deployment` · `Systems Programming` · `Competitive Programming`

---

## 📊 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=RudraKsh0091&show_icons=true&theme=tokyonight&hide_border=true" alt="Stats" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=RudraKsh0091&layout=compact&theme=tokyonight&hide_border=true" alt="Top Langs" />

<img src="https://streak-stats.demolab.com/?user=RudraKsh0091&theme=tokyonight&hide_border=true" alt="Streak" />

</div>

---

## 📫 Connect With Me

- 🌐 Portfolio: [rudraksh-codes-ai.netlify.app](https://rudraksh-codes-ai.netlify.app/)
- 💼 LinkedIn: [Rudraksh Garg](https://www.linkedin.com/in/rudraksh-garg-614b68323/)
- 📧 Email: [rudrakshgarg.ai@gmail.com](mailto:rudrakshgarg.ai@gmail.com)
- 🐙 GitHub: [RudraKsh0091](https://github.com/RudraKsh0091)
- 🤗 HuggingFace: [RudraKsh-00](https://huggingface.co/RudraKsh-00)

<div align="center">

<i>Building intelligent systems that don't just work in notebooks, they run in production.</i> 🚀

</div>