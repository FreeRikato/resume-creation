# About Myself

## Personal Information

- **Full Name**: Aravinthan R
- **Phone**: +91 9080310713
- **Email**: aravinthanrc@gmail.com
- **LinkedIn**: https://www.linkedin.com/in/aravinthan-r-97934b31b/
- **GitHub**: https://github.com/FreeRikato
- **Location**: Chennai, India

## Professional Summaries

### Full-Stack Engineer (2-page variant)
Full-Stack Engineer with 2+ years of professional experience across mobile, web, and research domains. Known for going deep on hard problems from memory-level crash diagnostics to scheduling optimization under complex manufacturing constraints. Comfortable reasoning about system design and scalability, with side projects that have reached real users. Thrives at the intersection of product and engineering, building things end-to-end with a bias toward correctness and measurable impact.

### Full-Stack AI Engineer (2-page variant)
Full-Stack AI Engineer with 2+ years of experience building production-grade AI backend systems across SaaS, education, and supply chain domains. Specialized in AI architecture, multi-agent orchestration, and scalable applications using React, Next.js, Node.js, LangGraph, MCP, Docker, and AWS. Experienced in developing RAG systems, autonomous AI agents, and voice AI solutions with strong expertise in cloud-native deployment, DevOps, and reliable AI infrastructure.

## Education

- **Institution**: Thiagarajar College Of Engineering
- **Degree**: M.Sc Data Science
- **Duration**: October 2020 -- May 2025
- **Location**: Madurai, Tamil Nadu

## Experience

### RootQuotient (December 2024 -- Present)
- **Role**: Software Developer
- **Location**: Chennai, India
- **Technologies**: Node.js, LLMs, Redis, React Native
- **Key Contributions**:
  - Engineered high-performance REST APIs for QCare using Node.js; optimized database queries and implemented caching strategies to reduce response times by 30% for high-traffic endpoints.
  - Architected a React Native--Unity bi-directional bridge for the PlayPixo educational app, enabling seamless state management between native mobile UI and heavy Unity game assets on both iOS and Android.
  - Received a company-wide Impact Award for resolving a critical Android memory crash through deep-dive profiling and root-cause analysis, achieving a 99% crash-free rate and stabilizing the core mobile application.

Context:
Qcare is a hostel management system where i built APIs in Node.js as backend engineer and PlayPixo is a kids educational app where i integrated unity in react native. Faced with crashes on android with the integration due to memory in background, Used android studio profiler (memory tab) to track Unity's heap location, adb shell dumpsys meminfo to monitor per-process memory, adb logcat to catch SIGSEV crashes. Patched library to release memory under pressure and kill unity app memory instead of hiding it based on view. The GraphRAG implementation was for chatbot in Qcare to help students get better contextual answers from user activity, logs and documents then for PlayPixo the notification system was revamped with llm-assisted summaries

### Indian Institute of Science (IISc) (July 2023 -- December 2023)
- **Role**: Research Intern
- **Location**: Bangalore, India
- **Technologies**: Python, Deep Learning, Scheduling Optimization
- **Key Contributions**:
  - Researched dynamic scheduling methodologies for semiconductor diffusion furnaces, modeling complex manufacturing constraints to optimize production throughput.
  - Developed a Deep Learning model to analyze historical job data and predict optimal scheduling strategies (Greedy Heuristics), reducing schedule generation time by 40% over legacy manual methods.
  - Built Python automations for dynamic personalized certificate generation and event card creation, streamlining bulk asset generation workflows for institutional events.

## Projects

### DermAI (2024)
- **Technologies**: Python, PyTorch, Hugging Face (transformers, PEFT, datasets), Unsloth, LoRA, Llama 3 8B, CNN, Tornado, GGUF
- **Description**: Fine-tuned Llama 3 8B end-to-end using LoRA via Unsloth on a curated medical dermatology dataset, using the Hugging Face PEFT and datasets libraries for data preprocessing and efficient adapter training. Built a CNN in PyTorch for image-based skin condition classification. Integrated the fine-tuned LLM as a conversational diagnostic chatbot for preliminary dermatology assessment. Exported model to GGUF format for quantized inference and served via a Tornado async web server to balance latency and cost.

### Mimir (2025)
- **Technologies**: Chrome Extension SDK, React, PDF.js, IndexedDB
- **Description**: Built a Chrome extension for batch text extraction across YouTube, Reddit, Twitter, PDFs, and web pages with specialized platform-aware parsers. Implemented multi-format exports, IndexedDB-backed searchable history, and an optimized caching layer with LRU eviction and concurrent extraction pipelines.

### StemGenie (2024)
- **Technologies**: Google Gemini, Python (Manim), Docker, React
- **Description**: Developed a generative video engine that converts natural language into advanced mathematical animations using Manim and Google Gemini with iterative prompting workflows. Engineered a secure Dockerized sandbox for isolated execution of LLM-generated Python code and integrated a live Browser IDE for real-time animation refinement.

### Bucky (2025)
- **Technologies**: Python, PySpark, XGBoost, Scikit-Learn, MLflow, Pandas, React
- **Description**: Built a PySpark pipeline to ingest and process personal banking transaction data from Axis Bank monthly statements, structuring raw financial records into an analytics-ready format. Trained an XGBoost regression model to predict investment growth with Linear Regression as a baseline, logging hyperparameters, RMSE and MAE metrics, and model artifacts across experiments using MLflow for systematic iteration. Delivered a React dashboard with spending trends, investment projections, and category-level breakdowns for a personalized financial overview.

### Financial Trading Analyst (2025)
- **Technologies**: Python, Google ADK, Gemini 2.5 Flash, BigQuery, AsyncIO
- **Description**: Architected a multi-agent GenAI pipeline using Google ADK's SequentialAgent with three specialized LLM agents: a real-time news researcher (grounded via Google Search), a quantitative analyst querying historical BigQuery patterns, and a lead synthesizer producing structured trade recommendations. Leveraged ADK session state and output_key bindings for context isolation across agents, ensuring deterministic orchestration without LLM-driven routing and preventing cross-agent history contamination. Executed the pipeline asynchronously using Runner.run_async with InMemorySessionService, enabling non-blocking multi-turn agent execution with Gemini 2.5 Flash as the underlying model.

### GraphGuard (2025)
- **Technologies**: Python, PyTorch, PyTorch Geometric (PyG), GraphSAGE, GNN, Yelp-Fraud dataset
- **Description**: Built a Graph Neural Network fraud detection system on the Yelp-Fraud dataset using PyTorch Geometric. Modeled user-review-product relationships as a heterogeneous graph and trained a GraphSAGE model to classify fraudulent reviews by aggregating neighborhood features across graph edges. Addressed severe class imbalance using weighted loss and oversampling strategies. Evaluated with AUC-ROC and F1 on the minority fraud class, benchmarking against MLP and logistic regression baselines to validate the value of structural graph features for fraud signal.

### HackNova (2025)
- **Technologies**: WebSockets, Redis, OWASP ZAP, Chrome Extension SDK
- **Description**: Built a real-time security Chrome extension using WebSockets and Redis Queues to offload vulnerability scanning while maintaining zero-latency UI performance. Integrated OWASP ZAP for automated JWT and URL interception, alongside dashboards for AI-driven vulnerability trend analysis and recurring risk detection.

### CursOps (2025)
- **Technologies**: Cursor SDK, Python, Telegram API, OpenClaw, Cloud VM Orchestration
- **Description**: Built a Telegram-based team-native agentic workflow platform with HITL validation, enabling collaborative repository management through a Kanban-style execution interface. Integrated OpenClaw automations and architected flexible cloud/self-hosted deployment support across Cursor VMs, AWS/GCP, and remote execution environments.

### Vishnu Billing (2025)
- **Technologies**: React Native, Expo, Drizzle ORM, SQLite, Hermes Agent
- **Description**: Built an offline-first cross-platform billing application using React Native and Expo with dashboards for invoices, inventory, and client management. Implemented a type-safe local data layer with Drizzle ORM and SQLite, while integrating Hermes Agent via MCP for conversational business analytics and insights.

## Certifications

- **AWS Certified Solutions Architect -- Associate** (AWS | 2026)
- **Full Stack Web Development Cohort 0--100** (100xDevs | 2024)

## Technical Skills

### Languages
Python, TypeScript, SQL, Go, Bash

### ML/DL & Fine-Tuning
PyTorch, TensorFlow, Hugging Face (transformers, PEFT, datasets), Unsloth, LoRA, Scikit-Learn, Pandas, MLflow

### Model Serving & Quantization
FastAPI, GGUF quantization, llama-cpp-python, Docker, LangChain

### Frontend & Mobile
React.js, Next.js, React Native, Tailwind CSS

### Backend & Systems
Node.js, Express.js, FastAPI, Redis, Docker, Kubernetes, AWS, Cloudflare
