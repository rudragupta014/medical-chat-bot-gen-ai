# 🩺 Medical Chatbot GenAI

An end-to-end Generative AI powered medical chatbot built using Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), vector databases, and Flask.

This project enables users to ask medical questions in natural language and receive context-aware responses generated from trusted medical reference material.

The system combines:

- PDF document ingestion
- Medical knowledge extraction
- Embedding generation
- Semantic search
- Retrieval-Augmented Generation (RAG)
- LLM-powered response generation
- Web-based chatbot interface

---

# 🚀 Project Highlights

## Key Features

| Feature | Description |
|---|---|
| Medical Question Answering | Ask health-related questions conversationally |
| Retrieval-Augmented Generation (RAG) | Uses retrieved medical context before generating responses |
| Vector Database Search | Semantic similarity search using embeddings |
| PDF Knowledge Extraction | Builds knowledge base from medical PDFs |
| Flask Web Application | Interactive browser-based chatbot UI |
| LangChain Integration | Modular orchestration for LLM workflows |
| Context-Aware Responses | Answers generated using retrieved medical documents |
| Embedding Pipeline | Converts medical text into searchable vector embeddings |
| Scalable Architecture | Modular structure for future model/database upgrades |

---

# 🧠 Tech Stack

## Generative AI & NLP

- LangChain
- OpenAI / LLM APIs
- Retrieval-Augmented Generation (RAG)
- HuggingFace Embeddings

## Backend & Frameworks

- Python
- Flask

## Vector Database & Search

- Pinecone / FAISS (depending on configuration)
- Semantic Search
- Vector Embeddings

## Data Processing

- PyPDF
- Text Chunking
- Document Processing Pipelines

---

# 📌 System Architecture

```text
Medical PDF Documents
          ↓
Document Loader
          ↓
Text Chunking
          ↓
Embedding Generation
          ↓
Vector Database Storage
          ↓
User Query
          ↓
Semantic Retrieval
          ↓
LLM Context Injection
          ↓
AI Generated Response
          ↓
Flask Web Interface
```

---

# 📂 Project Structure

```text
MedicalChatBot-GenAI/
│
├── Data/                          # Medical reference PDFs
│
├── research/                      # Research utilities and extracted pages
│   └── pdf_pages/
│
├── src/                           # Core application modules
│   ├── helper.py
│   ├── prompt.py
│   └── __init__.py
│
├── static/                        # Static assets (CSS/images)
├── templates/                     # HTML frontend templates
│
├── app.py                         # Flask application entry point
├── store_index.py                 # Vector database creation/indexing
├── template.py                    # Utility template functions
├── setup.py                       # Package setup
├── requirements.txt               # Project dependencies
├── README.md
└── LICENSE
```

---

# ⚙️ How It Works

## 1. Medical Knowledge Ingestion

The system loads medical PDF documents and extracts text content.

Examples:

- Medical encyclopedias
- Healthcare reference books
- Clinical documents

---

## 2. Text Chunking & Embedding

Large medical documents are split into smaller chunks.

Each chunk is transformed into vector embeddings using embedding models.

This enables:

- Semantic similarity search
- Fast retrieval
- Context-aware querying

---

## 3. Vector Database Storage

Embeddings are stored in a vector database.

The vector store allows the system to:

- Retrieve relevant medical context
- Match semantically similar questions
- Improve response accuracy

---

## 4. Retrieval-Augmented Generation (RAG)

When a user submits a question:

1. The query is embedded
2. Similar medical chunks are retrieved
3. Retrieved context is injected into the prompt
4. The LLM generates a grounded response

This reduces hallucinations and improves factual relevance.

---

## 5. Web Application Interface

The Flask frontend provides:

- Interactive chatbot UI
- Real-time responses
- Browser-based accessibility

---

# ▶️ Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/MedicalChatBot-GenAI.git
cd MedicalChatBot-GenAI
```

---

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Configure Environment Variables

Create a `.env` file:

```env
OPENAI_API_KEY=your_api_key
PINECONE_API_KEY=your_api_key
```

---

## 5. Build Vector Database

```bash
python store_index.py
```

This processes PDFs and stores embeddings in the vector database.

---

## 6. Run the Application

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5000
```

---

# 📊 Core Components

## 🔍 Semantic Search Engine

The retrieval system uses embeddings to locate medically relevant content.

Benefits:

- Better context retrieval
- Improved response grounding
- More relevant answers

---

## 🤖 Large Language Model Integration

The chatbot integrates LLMs for:

- Natural language understanding
- Medical response generation
- Conversational interaction

---

## 📚 PDF Knowledge Base

The system transforms static medical documents into a searchable AI knowledge base.

Capabilities:

- PDF parsing
- Chunk generation
- Embedding indexing
- Retrieval optimization

---

## 🌐 Flask Frontend

Provides a lightweight and interactive user interface for chatbot communication.

Features:

- User-friendly chat UI
- Fast response rendering
- Easy deployment

---

# 💼 Skills Demonstrated

This project showcases practical implementation of:

- Generative AI Systems
- Retrieval-Augmented Generation (RAG)
- LLM Integration
- Vector Databases
- NLP Pipelines
- Flask Development
- Semantic Search
- AI Application Deployment
- Prompt Engineering
- Document Processing Systems

---

# 📈 Why This Project Matters

This repository demonstrates the ability to build a production-style AI application combining:

- LLM orchestration
- backend engineering
- retrieval systems
- vector search
- AI deployment workflows

Relevant for roles in:

- Generative AI Engineering
- Machine Learning Engineering
- NLP Engineering
- AI Product Development
- Applied AI Research
- Backend AI Systems

---

# ⚠️ Current Limitations

- Responses depend on uploaded medical documents
- Not intended for clinical diagnosis
- Performance depends on embedding quality and retrieval accuracy
- Requires API access for some LLM providers

---

# 🔮 Future Improvements

Potential enhancements:

- Multi-document retrieval
- Medical citation references
- Conversation memory
- Voice-based interaction
- Docker deployment
- Authentication system
- Streaming responses
- Fine-tuned medical LLM integration
- Advanced evaluation metrics

---

# 📷 Recommended Demo Additions

To improve recruiter engagement, consider adding:

- Chatbot screenshots
- System architecture diagram
- Demo GIF/video
- Retrieval workflow visualization

Example:

```text
assets/
├── chatbot-demo.png
├── architecture.png
└── rag-workflow.png
```

---

# 📜 License

This project is licensed under the MIT License.

See the `LICENSE` file for details.

---

# 👤 Author

Rudra Gupta.
Built as a practical Generative AI + NLP application demonstrating Retrieval-Augmented Generation workflows and real-world AI system design.

If you found this project useful, consider starring the repository.

