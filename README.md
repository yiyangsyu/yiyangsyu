# Hi, I'm Yi-Yang Syu | 你好，我是徐翌洋 👋

## 👨‍💻 About Me | 關於我

Passionate about building intelligent systems through Machine Learning, Computer Vision, Multimodal AI, and LLM technologies. My research interests include AI learning methodologies, intelligent systems, and application-oriented AI technologies.

致力於運用機器學習、電腦視覺、多模態人工智慧及大型語言模型技術打造智慧系統。研究方向涵蓋人工智慧學習方法、智慧系統開發以及實際應用導向的 AI 技術。

---

## 📌 Current Status | 目前狀態

I recently earned my Master's degree from National Taipei University of Technology (NTUT). I am currently completing my mandatory military service and am scheduled to be discharged in April 2027. During my service, I continue to sharpen my algorithmic skills by updating my LeetCode progress on weekends, and I plan to progressively publish my thesis research and project implementations upon discharge.

Additionally, I completed the full OpenAI Academy certification series, including Apply AI at Work and Build with AI, gaining practical insights into building, deploying, and managing both personal and enterprise-level AI agents.

近期已取得國立臺北科技大學碩士學位。目前正在服兵役，預計於 2027 年 4 月退伍；服役期間仍利用假日持續精進演算法能力，不定時更新 LeetCode 解題進度，並預計在退伍後陸續公開碩士研究成果與相關專案實作。

此外，也完成了 OpenAI Academy 的《Apply AI at Work》與《Build with AI》全系列課程認證，具備個人與企業級 AI Agent 的建置、應用及管理實務認知。

---

## 🎓 Education | 學歷

- M.S. in Automation Technology, National Taipei University of Technology (2024-2026)
  - 國立臺北科技大學 自動化科技研究所 碩士 (2024-2026)｜[Lab Website](https://regal-jelly-ffe70e.netlify.app/) ｜ [M.S. Research / Coming Soon after Military Service](https://github.com/yiyangsyu/2026-ms-thesis)

- B.S. in Applied Artificial Intelligence, Ming Chuan University (2020-2024)
  - 銘傳大學 人工智慧應用學系 學士 (2020-2024)｜[Dept. Website](https://aai.mcu.edu.tw/) ｜ [B.S. Capstone Project / Coming Soon after Military Service](https://github.com/yiyangsyu/2024-bs-capstone)

---

## 🔬 Research Interests | 研究領域

- Machine Learning（機器學習）
- Deep Learning（深度學習）
- Computer Vision（電腦視覺）
- Multimodal AI & LLM Systems（多模態人工智慧與大型語言模型系統）

---

## 📚 Publications | 學術發表

### Published

Chia, T.-L., **Syu, Y.-Y.**, & Huang, P.-S. (2025).

   *A Novel Local Dimming Approach by Controlling LCD Backlight Modules via Deep Learning.*

   Information, 16(9), 815.

   DOI: https://doi.org/10.3390/info16090815

### Under Review

  A manuscript on continual learning for image classification.

  Submitted to *Image and Vision Computing*.

  Status: Under Review.

---

## 🏅 Awards & Honors | 獲獎紀錄

### B.S. Capstone Research
Deep Learning-Based Local Dimming Technology for Liquid Crystal Displays

- 🏅 Outstanding Undergraduate Research Award
  - Selected from departmental project champions in the university-wide undergraduate research competition.
  - 專題研究特優獎（全校專題競賽特優獎）｜[Link](https://github.com/yiyangsyu/research-awards/blob/main/Outstanding_Undergraduate_Research_Award.pdf)

- 🏅 Distinguished Undergraduate Research Award
  - Ranked 1st in the Department of Applied Artificial Intelligence.
  - 專題研究傑出獎（人工智慧應用學系專題競賽第一名）｜[Link](https://github.com/yiyangsyu/research-awards/blob/main/Distinguished_Undergraduate_Research_Award.pdf)

Resulting Publication:
- Chia, T.-L., Syu, Y.-Y., & Huang, P.-S. (2025)
  A Novel Local Dimming Approach by Controlling LCD Backlight Modules via Deep Learning.
  Information, 16(9), 815.

---

## 💡 Academic Activities | 學術活動

### 2024 NCHC × NVIDIA × OpenACC Hackathon

**Audio-MAE for Bird Song Pretraining**

- Team: NTUT Birdsong
- Role: Team Member
- Focus: Deep Learning Training Acceleration
- Technologies: Audio-MAE, Swin Transformer, Vision Transformer, Transformer Engine, NVIDIA A100
- **Key Results & Impact:**
  - Achieved **3.6× overall training speedup** (combining **1.3× software optimization** with hardware acceleration) on **2× NVIDIA A100 GPUs**.
  - Reduced GPU memory footprint and data transfer latency by migrating from FP32 to **FP8/FP16 mixed precision** via Transformer Engine.
  - Profiled and resolved GPU utilization bottlenecks using **NVIDIA Nsight Systems** and Tensor Core acceleration.

Featured by NCHC:
https://www.nchc.org.tw/Message/MessageView/3941?mid=165&page=1

*Project source code is not publicly available due to team ownership and collaboration agreements.*

---

## 🚀 Featured Projects | 精選專案

### Local AI Agent System for Business Laptops（商務筆電本地端運算 AI Agent 系統）
- **Overview | 專案簡介：**
  - Designed and deployed a privacy-first, locally executed AI Agent system optimized for standard business laptops without dedicated high-end GPUs.
  -  專為一般商務筆電（無需高階獨立顯卡）設計並部署的本地端 AI Agent 系統，兼顧資料隱私與離線運算效率。
- **Key Features & Architecture | 核心架構與特色：**
  - Local LLM Inference: Utilized quantized lightweight models via Ollama to achieve low-latency reasoning under constrained CPU/RAM resources.（透過 Ollama 部署量化輕量級模型，在有限的 CPU 與記憶體資源下實現低延遲推理。）
  - Multi-Agent Routing & Workflow Automation: Built an intent-routing orchestrator that dispatches user requests to specialized sub-agents, supporting both on-demand task execution and scheduled automated workflows.（建置具備意圖分流機制的主控 Agent，能依據使用者指令將任務派發至專屬子 Agent 處理，並支援排程自動化作業。）
  - Data Privacy & Human-in-the-Loop (HITL) Governance: Ensured 100% on-device processing to eliminate cloud API costs and data leakage risks, while integrating human-in-the-loop approval gates to keep critical execution decisions under user control.（確保 100% 裝置端本地處理以消除雲端 API 成本與機密外洩風險，並導入人工審查（HITL）確認機制，確保關鍵操作的最終執行權掌握在使用者手中。）
- **Tech Stack | 技術棧：**
  - 開發語言與擴充： Python、Open WebUI (Native Tools / Pipelines)
  - 推論引擎與模型： Ollama、Qwen (LLM)、BGE-M3 (Embedding)
  - 向量資料庫： ChromaDB
- **Repository:** [Link / Coming Soon after Military Service](https://github.com/yiyangsyu/lightweight-laptop-ai-agent)

---

## 📜 Professional Certifications | 專業證照與證明

- OpenAI Academy – Build with AI Learning Path (All Courses Completed), OpenAI (2026)
  - OpenAI Academy – Build with AI 學習路徑（全系列完課證明），OpenAI (2026)｜[Link](https://github.com/yiyangsyu/certificates/tree/main)｜[Notes](https://github.com/yiyangsyu/course-notes/tree/main/Build_with_AI)

- OpenAI Academy – Apply AI at Work Learning Path (All Courses Completed), OpenAI (2026)
  - OpenAI Academy – Apply AI at Work 學習路徑（全系列完課證明），OpenAI (2026)｜[Link](https://github.com/yiyangsyu/certificates/tree/main)｜[Notes](https://github.com/yiyangsyu/course-notes/tree/main/Apply_AI_at_Work)

- e-Enterprise Data Analyst Certification - Big Data Process and Analysis, Computer Skills Foundation (2023)
  - 企業電子化資料分析師－巨量資料處理與分析，財團法人中華民國電腦技能基金會 (2023)｜[Link](https://github.com/yiyangsyu/certificates/blob/main/Big_Data_Process_and_Analysis.pdf)

- TQC+ Artificial Intelligence Applications and Technologies - Professional Level, Computer Skills Foundation (2023)
  - 人工智慧應用與技術－專業級，財團法人中華民國電腦技能基金會 (2023)｜[Link](https://github.com/yiyangsyu/certificates/blob/main/AI_Applications_and_Technologies.pdf)

---

## 🛠 Skills | 技術技能

### Programming
- Python
- C
- R
- Git

### AI Frameworks
- PyTorch
- TensorFlow
- OpenCV

### AI Platforms & Tools
- Hugging Face
- Ollama

### Development & Systems
- Linux
- Docker
- GitHub

### AI Applications
- AI Agents & Agentic Workflows
- Multimodal AI
- LLM Systems
- Computer Vision

### Model Architectures
- Transformer-based Models
- CNN-based Models

---

## 🌟 Portfolio Overview | 個人作品總覽

This Github account contains my academic, research, and professional portfolio, including thesis work, research projects, technical implementations, certifications, and learning records.

本帳號收錄本人學術、研究與專業作品，包含論文研究、專題實作、技術開發、專業證照及學習紀錄。

### Contents

- 🎓 Master's Thesis & Research
- 💡 Undergraduate Capstone Project
- 🚀 AI & Software Projects
- 📜 Academic Credentials
- 🏅 Professional Certifications
- 📚 Course Notes
- ✅ Course Completion Certificates

---

## 📫 Contact | 聯絡方式

- Email: yiyangsyu@gmail.com
- GitHub: https://github.com/yiyangsyu
