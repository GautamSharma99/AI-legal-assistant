# ⚖️ AI Legal Assistant — RAG-Powered Legal Document Query System

An intelligent, terminal-based legal research assistant that uses **Retrieval-Augmented Generation (RAG)** to answer legal questions from uploaded PDF documents. Built with LangChain, OpenAI, and FAISS.

---

## 🏗️ Architecture

```
Legal PDF Document(s)
        ↓
   PDF Loader (PyPDF)
        ↓
   Text Chunking (RecursiveCharacterTextSplitter)
        ↓
   Embedding Generation (OpenAI Embeddings)
        ↓
   Vector Storage (FAISS)
        ↓
   Semantic Similarity Search (Retriever)
        ↓
   LLM Response Generation (ChatOpenAI)
        ↓
   Grounded Legal Answer + Citations
        ↓
   Terminal Output
```

### What is RAG?

**Retrieval-Augmented Generation (RAG)** is a technique that enhances LLM responses by first retrieving relevant information from a knowledge base, then using that information as context for generating answers. This approach:

- **Reduces hallucination** — the model answers from real documents, not imagination
- **Provides citations** — every answer can be traced back to source documents
- **Stays current** — the knowledge base can be updated without retraining the model

### What are Vector Embeddings?

Vector embeddings convert text into numerical representations (vectors) that capture semantic meaning. Similar texts produce similar vectors, enabling **semantic similarity search** — finding relevant passages even when the exact words differ from the query.

---

## 📁 Project Structure

```
AI-legal-assistant/
│
├── data/                  # Place your legal PDF documents here
│   └── .gitkeep
│
├── vectordb/              # Auto-generated FAISS vector database
│
├── src/
│   ├── __init__.py        # Package initializer
│   ├── config.py          # Centralized configuration & constants
│   ├── ingest.py          # PDF loading, chunking, embedding pipeline
│   ├── retriever.py       # FAISS vector store loading & similarity search
│   ├── llm.py             # ChatOpenAI wrapper & answer generation
│   ├── prompts.py         # System prompt & prompt template engineering
│   └── utils.py           # Terminal display & formatting utilities
│
├── main.py                # Application entry point
├── requirements.txt       # Python dependencies
├── .env.example           # Environment variable template
├── .gitignore             # Git ignore rules
├── architecture.md        # Product Requirements Document
└── README.md              # This file
```

---

## 🚀 Setup & Installation

### Prerequisites

- Python 3.11+
- OpenAI API key ([Get one here](https://platform.openai.com/api-keys))

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/AI-legal-assistant.git
cd AI-legal-assistant
```

### Step 2: Create a virtual environment

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and add your OpenAI API key:

```env
OPENAI_API_KEY=sk-your-actual-api-key
```

### Step 5: Add PDF documents

Place your legal PDF documents in the `data/` directory:

```
data/
└── constitution.pdf
```

---

## 💻 Usage

### Run the application

```bash
python main.py
```

On first run, the system will detect that no vector database exists and offer to run ingestion automatically.

### Run ingestion separately (optional)

```bash
python -m src.ingest
```

### Example interaction

```
============================================================
  ⚖️   AI LEGAL ASSISTANT  (RAG-Powered)
============================================================

  ⏳ Loading vector database...
  ✅ System ready.

  Type your legal question below.
  Type 'exit', 'quit', or 'q' to quit.

============================================================
  Ask Legal Question:
  > What is Article 21?

============================================================
  📜  ANSWER
============================================================

  Article 21 of the Constitution of India guarantees the
  protection of life and personal liberty. It states that
  no person shall be deprived of his life or personal
  liberty except according to procedure established by law.

------------------------------------------------------------
  📎  SOURCES
------------------------------------------------------------

  1. constitution.pdf | Page 32
  2. constitution.pdf | Page 33

============================================================
```

---

## 📝 Sample Legal Questions

Try these queries to test the system:

- `What is Article 21?`
- `What are fundamental rights?`
- `What is punishment for theft?`
- `Explain Article 19.`
- `What is right to equality?`
- `What are directive principles of state policy?`
- `Explain the right to freedom of speech.`

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.11+ |
| Framework | LangChain |
| LLM | OpenAI GPT (ChatOpenAI) |
| Embeddings | OpenAI Embeddings |
| Vector DB | FAISS (faiss-cpu) |
| PDF Parser | PyPDF |
| Env Management | python-dotenv |

---

## 🔮 Future Scope

This Phase-1 implementation lays the foundation for exciting future enhancements:

- **Multi-PDF Support** — process and query across multiple legal documents simultaneously
- **Case Summarization** — automatically generate summaries of lengthy legal cases
- **Legal Precedent Recommendation** — suggest related cases and precedents
- **Multilingual Support** — support for Hindi and regional languages
- **Voice Assistant** — voice-based legal query interface
- **FastAPI Backend** — REST API for integration with other systems
- **Streamlit UI** — web-based graphical user interface
- **Judge Assistance System** — AI-powered case research for judiciary
- **Predictive Legal Analytics** — predict case outcomes based on historical data

---

## 📄 License

This project is developed for educational purposes as a college major project.

---

## 🙏 Acknowledgments

- [LangChain](https://www.langchain.com/) — for the RAG framework
- [OpenAI](https://openai.com/) — for embeddings and language models
- [FAISS](https://github.com/facebookresearch/faiss) — for efficient vector similarity search