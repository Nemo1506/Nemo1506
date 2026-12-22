# Nemaan Shaikh

### Data Analytics | Python Development | Artificial Intelligence & Machine Learning

<p align="left">
  <a href="https://github.com/Nemo1506">
    <img src="https://img.shields.io/badge/GitHub-Nemo1506-181717?style=flat-square&logo=github" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/nemaan-shaikh-286249389">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" />
  </a>
  <a href="mailto:shaikh.nemaan1510@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact_Me-D14836?style=flat-square&logo=gmail" alt="Email" />
  </a>
</p>

I'm an **Artificial Intelligence & Machine Learning** undergraduate at **Symbiosis Institute of Technology, Pune**, interested in transforming data into meaningful insights and building intelligent, data-driven applications.

My work combines Python development, data analysis, machine learning, visualization and AI-assisted application development. I enjoy working across the complete development process, from preparing and cleaning datasets to developing models, building dashboards and implementing practical solutions.

- 🎓 **B.Tech. Artificial Intelligence & Machine Learning (2024–2028)**
- 🐍 Python-focused developer with an interest in Data Science
- 📊 Interested in Data Analytics, Business Intelligence and Predictive Analytics
- 🤖 Exploring Machine Learning, Deep Learning and Agentic AI
- 🛠️ Interested in AI-assisted development, rapid prototyping and problem-solving
- 📍 **Pune, Maharashtra, India**

---

## 🛠️ Technical Skills

**Programming & Data Analysis**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Data Visualization & Business Intelligence**  
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)

**Database & Development**  
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**AI & Machine Learning**  
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-EB5424?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=flat-square)

---

## 🚀 Featured Projects

### 1. RoadWatch AI
**Road Hazard Intelligence, Spatial-Visual Deduplication & Roughness Telemetry Platform**

A live, deployed road-monitoring web platform combining computer vision, geospatial deduplication, and civic alert automation.
- Built a modular **FastAPI** backend with image upload analysis, **patrol video keyframe extraction**, and a **6-tab operations console** (Leaflet map, Complaint Desk `OPEN → REPORTED → RESOLVED`, and interactive **3D RANSAC depression preview**).
- Engineered an atomic **3-stage deduplication pipeline** (Haversine `≤ 8 m` / **PostGIS `ST_DWithin`**, circular heading `≤ 45°`, and best-match L2-normalized **cosine similarity** with `pgvector` SQL RPCs).
- Implemented **Welford's online algorithm** (`ddof=1` sample std dev) for Z-axis accelerometer road roughness heatmaps and a **48-hour geospatial cooldown** civic alert gate.
- Includes pluggable **RF-DETR / SegFormer / ResNet50** neural pipeline + **Flutter** edge sensor source + **Cloudflare Tunnel** configs; verified by **16/16 unit & E2E tests** and live on Render.

**Tech Stack:** `Python` · `FastAPI` · `OpenCV` · `PostgreSQL (PostGIS, pgvector)` · `Flutter` · `Docker`  
[📂 View Project](https://github.com/Nemo1506/roadwatch-ai) · [🌐 Live Demo](https://roadwatch-ai-huv6.onrender.com)

### 2. Voxora AI
**Enterprise Autonomous Voice Intelligence Platform**

Full-duplex AI voice agent platform for e-commerce customer support with multi-agent orchestration and observability.
- Built **9 modular microservices** and **13 API contracts** with a **6-agent LangGraph orchestrator**, hybrid RAG (PDF/DOCX upload + citations), and Kafka-compatible event processing.
- Includes adaptive conversational memory, tamper-evident audit chain, **29/29 passing tests**, and an automated **8-metric evaluation harness** (`RAG Recall@3: 100%`, `Hallucination Rate: 0%`).

**Tech Stack:** `Python` · `FastAPI` · `LangGraph` · `RAG` · `Docker` · `SQLite / PostgreSQL`  
[📂 View Project](https://github.com/Nemo1506/voxora-ai) · [🌐 Live Demo](https://voxora-ai-itoc.onrender.com)

### 3. StockSense AI
**Multi-Agent Inventory Intelligence & Demand Forecasting System**

An intelligent inventory decision-support system combining data analytics, forecasting and multi-agent orchestration.
- Integrated a retail inventory dataset containing **73,100 records**.
- Implemented data validation, schema checking and preprocessing workflows.
- Developed chronological demand forecasting using moving averages and **Ridge regression**.
- Implemented inventory risk analysis, stockout assessment and replenishment calculations.
- Designed a six-agent workflow using **LangGraph** with independent verification and correction mechanisms.
- Integrated policy retrieval using TF-IDF-based RAG.

**Tech Stack:** `Python` · `Pandas` · `Scikit-learn` · `LangGraph` · `Streamlit` · `Plotly`  
[📂 View Project](https://github.com/Nemo1506/StockSense-AI) · [🌐 Live Demo](https://stocksense-ai-3jlf.onrender.com)

### 4. EcoSort AI
**AI-Powered Waste Classification & Circular Material Intelligence**

An AI-powered sustainability application designed to classify waste and provide intelligent waste-management recommendations.
- Integrated and prepared a multi-class waste image dataset.
- Developed a **MobileNetV2** transfer-learning pipeline.
- Implemented explainable AI using **Grad-CAM** visualization.
- Developed classification and material analysis workflows.
- Designed a municipal waste-segregation rules engine supporting multiple regions.
- Built an interactive **Streamlit** application.

**Tech Stack:** `Python` · `PyTorch` · `MobileNetV2` · `Streamlit` · `Grad-CAM`  
[📂 View Project](https://github.com/Nemo1506/ecosort-ai) · [🌐 Live Demo](https://ecosort-ai-g11o.onrender.com)

### 5. TheImposterCheck
**Multi-Modal AI Identity Verification & Digital Forensics**

An AI-based platform for examining identity documents and media through multiple forensic analysis techniques.
- Developed data-processing and feature-extraction workflows.
- Integrated OCR and computer vision for document analysis.
- Implemented image forensic techniques including **Error Level Analysis** and noise residual analysis.
- Explored **EfficientNetB0** and **XGBoost**-based risk classification.
- Developed a **FastAPI** backend and forensic analysis dashboard.

**Tech Stack:** `Python` · `FastAPI` · `OpenCV` · `TensorFlow` · `Scikit-learn` · `XGBoost`  
[📂 View Project](https://github.com/Nemo1506/TheImposterCheck)

### 6. ParkSpot+
**Smart Parking Management & Analytics System**

A full-stack parking management application with operational analytics.
- Developed parking availability and booking workflows.
- Implemented vehicle-based parking selection and dynamic pricing.
- Built an administrative dashboard for revenue and occupancy monitoring.
- Integrated booking history and parking utilization information.

**Tech Stack:** `React` · `Vite` · `Node.js` · `Express` · `JavaScript`  
[📂 View Project](https://github.com/Nemo1506/-ParkSpot-) · [🌐 Live Demo](https://parkspot-plus.onrender.com)

### 7. MedVault
**Secure Healthcare Records & Health-ID Management System**

A Java-based healthcare records application focused on secure data management.
- Developed healthcare record management and database integration.
- Implemented role-based access control and secure authentication.
- Integrated **AES-based encryption**, **PBKDF2** and **BCrypt**.
- Implemented audit logging and controlled document sharing.

**Tech Stack:** `Java` · `JavaFX` · `MySQL` · `Cryptography`  
[📂 View Project](https://github.com/Nemo1506/MedVault)

---

## 💼 Project Contributions & Practical Experience

*My practical experience comes from independent development and collaborative technical projects rather than formal company employment or internships.*

**Data Analysis & Data Preparation**
- Worked with structured datasets for data preparation, cleaning and preprocessing.
- Contributed to validation of data, handling inconsistent records and preparing datasets for analysis and modelling.
- Explored datasets to identify patterns and support data-driven workflows.

**AI-Assisted Development & Rapid Prototyping**
- Used AI-assisted development workflows to accelerate application prototyping and implementation.
- Contributed to debugging, refining application logic and integrating different software components.
- Worked on developing functional prototypes and improving existing project workflows.

**Project Collaboration**
- Collaborated with senior students on technical projects.
- Contributed to data preprocessing and visualization tasks.
- Supported implementation and refinement of project components.

---

## 🎯 Current Learning Focus

- **Advanced SQL:** Joins, CTEs, Subqueries and Window Functions.
- **Advanced Excel and Power BI** dashboard development.
- **Exploratory Data Analysis** and Statistical Analysis.
- **Predictive Analytics** and Machine Learning.
- End-to-end **data analytics pipelines**.
- **Agentic AI** and multi-agent systems.

---

## 📊 GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Nemo1506&show_icons=true&theme=tokyonight&hide_border=true" height="165" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nemo1506&layout=compact&theme=tokyonight&hide_border=true" height="165" alt="Top Languages" />
</p>

---

## 🤝 Let's Connect

I'm interested in connecting with people working in Data Analytics, Data Science, Machine Learning and AI development.

- **GitHub:** https://github.com/Nemo1506
- **LinkedIn:** https://linkedin.com/in/nemaan-shaikh-286249389
- **Email:** [shaikh.nemaan1510@gmail.com](mailto:shaikh.nemaan1510@gmail.com)

<p align="center">
  <i>Always learning. Always building. Simply Nemaan.</i>
</p>
