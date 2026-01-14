# 🏛️ NITI AI — Government Scheme Intelligence Platform (RAG)

NITI AI is an AI-powered **Government Scheme Recommendation & Guidance System** built using **Retrieval-Augmented Generation (RAG)**.  
It helps Indian citizens **discover relevant government schemes**, **check eligibility**, and **understand application steps** through a conversational, ChatGPT-like interface.

---

## 📸 Screenshots

> _Application flow showcasing scheme discovery, eligibility checks, and guided application steps._

![Screenshot 1 – Scheme Recommendation](./screenshots/screenshot-1.png)
![Screenshot 2 – Scheme Details & Eligibility](./screenshots/screenshot-2.png)
![Screenshot 3 – Eligibility Decision](./screenshots/screenshot-3.png)
![Screenshot 4 – Step-by-Step Application Guide](./screenshots/screenshot-4.png)

> 📌 **Note:** Replace the image files inside the `/screenshots` folder with your actual UI screenshots.

---

## 🚀 Problem Statement

Government welfare schemes in India are:
- Scattered across multiple portals
- Difficult to understand due to complex eligibility rules
- Hard to navigate for first-time applicants

As a result, **eligible citizens often miss benefits** simply due to lack of clarity.

---

## 💡 Solution

NITI AI solves this by:
- Indexing official government scheme data
- Using **semantic search (vector embeddings)** to retrieve relevant schemes
- Applying **RAG-based reasoning** to avoid hallucinations
- Providing **clear eligibility decisions and application steps**
- Offering a **chat-based experience** accessible to non-technical users

---

## 🧠 Key Features

- 🔍 **Semantic Scheme Discovery**
- 🤖 **RAG-based AI Responses (Grounded in Data)**
- ✅ **Eligibility Checking with Clear Reasoning**
- 📝 **Step-by-Step Application Guidance**
- 💬 **ChatGPT-like UI with Persistent Chats**
- 🔐 **JWT Authentication**
- 📂 **User-wise Chat History**

---

## 🏗️ System Architecture

User (React UI)
↓
FastAPI Backend
↓
RAG Pipeline
├── Hugging Face Embeddings
├── Pinecone Vector Database
├── MongoDB (Chats, Messages, Metadata)
└── Groq LLM (Reasoning & Generation)

---

## 🧩 Tech Stack

### Frontend
- React
- Tailwind CSS
- Axios

### Backend
- FastAPI
- Python 3.11
- JWT Authentication

### AI / RAG
- Hugging Face Embeddings (`sentence-transformers/all-MiniLM-L6-v2`)
- Pinecone (Vector Database)
- Groq LLM API
- Custom RAG Pipeline (no heavy LangChain runtime dependency)

### Database
- MongoDB

### Deployment
- Modal (AI workloads)
- Render (API hosting)

---

## 🔁 RAG Pipeline Flow

1. Government scheme documents are **chunked**
2. Embeddings generated using **Hugging Face**
3. Stored in **Pinecone Vector DB**
4. User query → **semantic similarity search**
5. Top-K relevant chunks retrieved
6. LLM generates:
   - Scheme recommendation
   - Eligibility explanation
   - Application steps  
   (strictly grounded in retrieved context)

---

## 📡 Core API Endpoints

### Authentication
- `POST /auth/register`
- `POST /auth/login`

### Chats
- `POST /chats`
- `GET /chats`
- `GET /chats/{chatId}`
- `PATCH /chats/{chatId}` (rename)
- `DELETE /chats/{chatId}`

### Messages
- `POST /messages`
- `GET /messages/{chatId}`

### AI
- `POST /ai/recommend-schemes`

---

## 🔐 Environment Variables

```env
# MongoDB
MONGO_DB_URI=
MONGO_DB_NAME=

# JWT
JWT_SECRET_KEY=
JWT_ALGORITHM=

# AI
GROQ_API_KEY=

# Pinecone
PINECONE_API_KEY=
PINECONE_ENVIRONMENT=
PINECONE_INDEX_NAME=

# Embeddings
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
