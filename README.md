# Student Assistant Agentic AI

**Rudhra** is an intelligent, multimodal **Student Assistant Agentic AI** built on a **LangGraph** unified agent controller, combining a **FastAPI** backend with a **Next.js** web frontend. It empowers students and learners with:

- **Multimodal Input Processing**: Accepts text, images (Vision Model), voice (Speech-to-Text), and multilingual queries (Translation Pipeline).
- **RAG & Semantic Retrieval**: Indexes study materials and PDFs in a **FAISS** vector database for accurate, context-aware Q&A.
- **Academic Planning & Exam Evaluation**: Tracks study schedules with dual **PostgreSQL** sync and evaluates exam sheets using **OCR + OpenCV**.
- **Real-Time Search & MCP Tools**: Routes queries to **Tavily Web Search** and executes actions across **GitHub, Filesystem, and Calendar** via MCP, backed by persistent **Context Memory** and **GPT-4o-mini**.

---

## 🏗️ Project Architecture

![Project Architecture](assets/architecture.jpg)

---

## 🎥 Project Video Demo

[Watch Project Video Demo](https://drive.google.com/file/d/1AdV224gysBi6f2WudED3WiIeIxm5R4jK/view?usp=sharing)

---

## 🚀 Key Features

### 1. 📚 Advanced RAG Mode (Chat with PDF)
- **High-Precision Indexing**: Uses FAISS for lightning-fast vector search.
- **Configurable Retrieval**: Optimized with a chunk size of 1000 and top-k retrieval of 5.
- **Dynamic Connection**: Effortlessly connect to different materials from your knowledge library.

### 2. 🧠 Unified Agent Brain
- **Tool-Augmented Intelligence**: Integrated with GitHub, Filesystem, and Local Calendar via MCP (Model Context Protocol).
- **Real-Time Web Search**: Uses Tavily for hyper-accurate, hallucination-free search results with 2026 data enforcement.
- **Visual Intelligence**: Generate high-fidelity images using FLUX and analyze uploaded images with vision models.

### 3. 📝 Exam & Learning Mode
- **Question Extraction**: Automatically extract questions and MCQs from uploaded documents.
- **Smart Evaluation**: AI-driven answer grading and feedback.
- **Mind Map Generator**: Visualize complex concepts with auto-generated interactive mind maps.

### 4. 🔒 Secure & Personalized
- **Cinematic Auth**: A premium, "hacker-style" login experience with system initialization sequences.
- **Deep Personalization**: Persistent user context storage to tailor responses to your specific background and preferences.

---

## 🛠️ Tech Stack

### **Backend**
- **Core**: Python, FastAPI
- **AI Orchestration**: LangChain, LangGraph
- **Vector Database**: FAISS
- **Models**: OpenAI (`GPT-4o-mini`), Gemini (Transcription), NVIDIA (Vision/LLM)
- **Database**: PostgreSQL (via Psycopg), JSON-based persistent states

### **Frontend**
- **Next.js**: A modern, responsive web UI located in `/rudhra-ui`
- **Styling**: Vanilla CSS with cinematic animations and rich aesthetics

---

## 📦 Installation & Setup

### Prerequisites
- Python 3.10+
- Node.js & npm (for the web UI)
- API Keys: OpenAI/OpenRouter, Gemini, NVIDIA, Tavily

### 1. Backend Setup
```bash
# Create and activate virtual environment
python -m venv myenv
source myenv/bin/activate  # On Windows use `myenv\Scripts\activate`

# Install dependencies
pip install -r requirements.txt

# Configure environment variables
# Create a .env file with the following keys:
# OPENAI_API_KEY=your_openai_key
# GEMINI_API_KEY=your_gemini_key
# NVIDIA_API_KEY=your_nvidia_key
# TAVILY_API_KEY=your_tavily_key
# DATABASE_URL=postgresql://user:password@localhost:5432/rudhra
```

### 2. Frontend Setup (Next.js)
```bash
cd rudhra-ui
npm install
npm run dev
```

### 3. Running the API Server
```bash
uvicorn api_server:app --reload --port 8001
```

---

## 💡 Sample Use Cases

- **Study & RAG Q&A**: *"Summarize Chapter 4 from my uploaded DBMS PDF and generate 5 practice MCQs."*
- **Exam Evaluation**: *"Grade my uploaded answer sheet against the rubric and highlight missing key points."*
- **Academic Planning & MCP**: *"Schedule my OS revision for tomorrow at 6 PM in my calendar and fetch the latest syllabus updates."*

---

## 📂 Project Structure

- `api_server.py`: The heart of the system, exposing REST & Streaming endpoints.
- `backend.py`: The LangGraph-based agent logic and tool definitions.
- `ingest_service.py`: PDF processing and FAISS indexing pipeline.
- `rag.py`: RAG logic and LLM configurations.
- `rudhra-ui/`: The modern Next.js frontend application.
- `exam_mode.py` & `score.py`: Learning and evaluation modules.
- `mcp_tools.py`: Connectors for local and remote tool execution.

---

## 🛡️ License
Licensed under the **MIT License**.
