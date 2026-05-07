# 🔎 InsightAgent AI

An advanced **AI-powered research assistant** built using LangChain, Groq LLMs, Retrieval-Augmented Generation (RAG), and dynamic tool orchestration.

Unlike traditional chatbots, this system behaves like an intelligent AI agent capable of:
- understanding conversational context
- dynamically selecting tools
- answering from PDFs and websites
- performing live web research
- remembering previous interactions

---

# 🚀 Features

## 🧠 Conversational Memory
- Remembers previous conversations
- Handles follow-up questions naturally
- Resolves references like:
  - “them”
  - “those papers”
  - “compare all 3”
- Context-aware AI reasoning

---

## 🌐 Multi-Source Knowledge Retrieval

Supports querying from multiple sources:

- 🔍 Live Web Search
- 📄 Arxiv Research Papers
- 📖 Wikipedia
- 🌐 Custom URLs
- 📕 Uploaded PDFs

---

## ⚡ Dynamic Tool Routing (Agentic AI)

The AI autonomously decides:
- which tool to use
- when to use it
- how many tools to combine

Examples:
- Research questions → Arxiv
- Latest information → Web Search
- PDF questions → PDF Retriever
- General knowledge → Wikipedia

---

## 📚 Retrieval-Augmented Generation (RAG)

Implements complete RAG pipeline:
- document chunking
- embeddings generation
- vector search
- semantic retrieval
- context-aware answer generation

---

## 🔎 Explainable AI / Transparent Reasoning

Displays:
- tools used
- queries sent
- intermediate reasoning
- observations received
- final synthesized answer

This improves:
- transparency
- debugging
- trustworthiness

---

## 📕 Dynamic PDF Chat

Users can:
- upload PDFs in real time
- instantly create embeddings
- ask questions from uploaded documents

---

## 🌐 Website Knowledge Injection

Users can:
- add custom URLs
- create retrievers dynamically
- ask contextual questions from websites

---

# 🏗️ Architecture

```text
                ┌───────────────────┐
                │    User Query     │
                └─────────┬─────────┘
                          │
                          ▼
               ┌────────────────────┐
               │ Conversation Memory │
               └─────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │   LangChain Agent   │
              │  (Tool Orchestrator)│
              └─────────┬───────────┘
                        │
      ┌─────────────────┼─────────────────┐
      ▼                 ▼                 ▼
┌────────────┐   ┌──────────────┐   ┌────────────┐
│ DuckDuckGo │   │   Wikipedia  │   │   Arxiv    │
└────────────┘   └──────────────┘   └────────────┘
                        │
                        ▼
            ┌────────────────────────┐
            │ URL/PDF RAG Retrievers │
            └────────────────────────┘
                        │
                        ▼
                ┌─────────────┐
                │ Final Answer│
                └─────────────┘
```

---

# 🛠️ Tech Stack

## AI / LLM
- LangChain
- Groq


## RAG & Retrieval
- FAISS
- HuggingFace Embeddings
- RecursiveCharacterTextSplitter

## Data Sources
- Arxiv API
- Wikipedia API
- DuckDuckGo Search
- WebBaseLoader
- PyPDFLoader

## Frontend
- Streamlit

---

# 📂 Project Structure

```bash
project/
│
├── app.py
├── requirements.txt
├── .env
├── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/InsightAgent-AI.git

cd InsightAgent-AI
```

---

## 2️⃣ Create Virtual Environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / Mac

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Setup Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

---

# ▶️ Run Application

```bash
streamlit run app.py
```

---

# 🧪 Example Use Cases

## 📕 PDF Chat
Upload:
- research papers
- notes
- reports
- books

Ask:
- “Summarize chapter 2”
- “What are the main findings?”
- “Compare the methods used”

---

## 🌐 Website QA

Add URLs like:
- blogs
- documentation
- news articles

Ask:
- “Explain this article”
- “Summarize key points”
- “What technologies are mentioned?”

---

## 📄 Research Assistant

Ask:
- “Latest papers on RAG”
- “Research about transformers”
- “Explain diffusion models”

---

## 🔍 Live Search

Ask:
- latest AI news
- technology trends
- current events

---

# 🎯 Key Innovations

## ✅ Multi-Source Agentic AI
Not a basic chatbot — a dynamic AI agent capable of tool selection and reasoning.

## ✅ Memory-Aware Conversations
Understands contextual follow-up questions naturally.

## ✅ Real-Time Knowledge Injection
Users can dynamically add PDFs and URLs without retraining.

## ✅ Explainable AI
Shows complete reasoning trace and tool usage.
---

# 👨‍💻 Author
## Pratham Raj
