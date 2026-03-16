# 🧠 AI Medical Chatbot using RAG (MediBot)

An **AI-powered Medical Chatbot** that answers user queries from medical documents using **Retrieval Augmented Generation (RAG)**.  
The system processes medical PDFs, converts them into vector embeddings, and retrieves relevant information to generate accurate responses using a Large Language Model.

This project demonstrates how **LLMs can be enhanced with external knowledge sources** using a vector database.

---

# 🚀 Features

- 📄 Ask questions from medical PDF documents
- 🧠 Retrieval Augmented Generation (RAG)
- 🔍 Semantic search using vector embeddings
- ⚡ Fast response with FAISS vector database
- 💬 Interactive chatbot interface using Streamlit
- 🤖 Powered by HuggingFace LLM models

---

# 🏗 Project Architecture

The project follows a **3-phase pipeline architecture**.

## Phase 1 — Setup Memory for LLM

- Load medical PDF documents
- Split documents into smaller chunks
- Generate embeddings for each chunk
- Store embeddings in FAISS vector database

## Phase 2 — Connect Memory with LLM

- Setup Large Language Model (Mistral via HuggingFace)
- Connect vector database with LangChain
- Retrieve relevant chunks
- Generate contextual responses

## Phase 3 — Chatbot Interface

- Streamlit based UI
- User asks medical questions
- System retrieves relevant documents
- LLM generates final answer

---

# 🛠 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| LangChain | LLM application framework |
| HuggingFace | Model hosting and inference |
| Mistral LLM | Language model |
| FAISS | Vector database for embeddings |
| Streamlit | Chatbot user interface |
| VS Code | Development environment |

---

# 📂 Project Structure
medical-chatbot/
│
├── data/ # Medical PDFs
├── vectorstore/ # FAISS vector database
├── app.py # Streamlit chatbot interface
├── ingest.py # Document processing & embeddings
├── requirements.txt # Dependencies
└── README.md


# ⚙ Installation

## 1️⃣ Clone the Repository
python -m venv venv
## 2️⃣ Create Virtual Environment
venv\Scripts\activate
## 3️⃣ Install Dependencies

pip install -r requirements.txt



# 💡 Example Use Cases

- Medical information assistant
- Healthcare document Q&A system
- Research paper summarization
- Hospital knowledge assistant



