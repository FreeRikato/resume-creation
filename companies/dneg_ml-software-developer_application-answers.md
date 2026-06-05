# DNEG -- ML Software Developer Application Answers

## Q1: Kindly provide a summary of your overall experience on the projects worked on, contributions and challenges.

My experience spans the full ML lifecycle across industry and research settings. At RootQuotient, I work on production systems under real-world constraints: I diagnosed a critical Android memory crash caused by Unity heap pressure using low-level Linux profiling tools (adb, dumpsys meminfo), patched the library to release memory on demand, and brought the crash-free rate to 99%, earning a company-wide Impact Award. I also built a GraphRAG-based chatbot that combines vector search with entity relationship graphs, and architected asynchronous job pipelines using RabbitMQ that decoupled time-sensitive operations from synchronous request paths.

At IISc, I owned an end-to-end deep learning project for semiconductor scheduling optimization: designing the model, engineering features from industrial manufacturing data, and evaluating against legacy manual methods, achieving a 40% reduction in schedule generation time. The key challenge was modeling complex domain constraints with limited labeled data.

Across personal projects, I fine-tuned Llama 3 8B using LoRA and deployed it via a Dockerized FastAPI service with GGUF quantization (DermAI), built a PySpark ingestion pipeline with MLflow experiment tracking for financial forecasting (Bucky), engineered a sandboxed generative video engine that safely executes LLM-generated Manim code to mitigate RCE risks (StemGenie), and trained a GraphSAGE model on a heterogeneous graph to detect fraudulent reviews under severe class imbalance (GraphGuard). A recurring challenge across these projects has been bridging research-quality models to production constraints: managing inference latency, resource cost, and deployment stability.

---

## Q2: Please tell us about your future career goals and motivation behind applying to this role.

My goal is to build ML systems that operate reliably inside complex, high-stakes production pipelines, where the gap between a working model and a deployed, observable, maintainable system is the real engineering problem. That is precisely the space DNEG operates in.

Visual effects production is one of the most technically demanding domains for applied ML: the data is high-dimensional (images, sequences, geometry), the pipelines are deep and tightly coupled, and the correctness bar is set by human perception. I am drawn to that specificity. Working on ML tooling and automation at DNEG would push me to think rigorously about inference efficiency, pipeline integration, and failure modes in ways that generic software roles do not.

My background is deliberately cross-disciplinary. I have worked on quantized LLM inference, GNN training, image classification, scheduling optimization, and asynchronous distributed systems. At DNEG I want to bring that breadth into a single coherent focus: making ML work reliably inside a world-class production environment. Longer term, I want to develop deep expertise in ML systems for computer vision and generative media, and DNEG represents the clearest possible path to that.
