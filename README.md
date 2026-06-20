# 🤖 Smart Document Q&A using RAG — Semantic Search + Generative AI

A beginner-friendly implementation of a **Retrieval Augmented Generation (RAG)** pipeline built from scratch using Python. This project was developed as part of the IISc AI/ML workshop (May 2026).

---

## 📌 What is RAG?

**RAG (Retrieval Augmented Generation)** is a technique that makes AI smarter by:
1. **Retrieving** the most relevant information from a knowledge base
2. **Feeding** that information to a language model
3. **Generating** a grounded, accurate answer

This prevents the AI from making things up (hallucinating) by giving it real context to work with.

---

## 🧠 How it Works

```
User Query
    │
    ▼
[ Embedding Model ]       ← converts text to vectors
    │
    ▼
[ Cosine Similarity ]     ← finds most relevant chunks
    │
    ▼
[ Threshold Filter ]      ← rejects low-confidence matches
    │
    ▼
[ Top-K Retrieval ]       ← picks best 2 chunks
    │
    ▼
[ Prompt Builder ]        ← wraps context + question
    │
    ▼
[ LLM (OpenRouter) ]      ← generates the final answer
    │
    ▼
  Answer ✅
```

---

## ✨ Features

- 🔍 **Semantic Search** — finds relevant text using sentence embeddings, not just keyword matching
- 🚫 **Hallucination Control** — similarity threshold rejects irrelevant answers
- 📄 **Multi-chunk Retrieval** — retrieves top 2 chunks so answers spread across sentences are captured
- 🤖 **AI-Generated Answers** — uses OpenRouter's free GPT model to synthesize a final response
- 🔐 **Secure API Key Handling** — uses Google Colab Secrets, never hardcoded

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| `sentence-transformers` | Text embeddings (`all-MiniLM-L6-v2`) |
| `nltk` | Sentence tokenization, POS tagging |
| `openai` (via OpenRouter) | LLM for answer generation |
| `Google Colab` | Runtime environment |

---

## 🚀 Getting Started

### 1. Open in Google Colab
Click below to open the notebook directly in Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com)

Or go to [colab.research.google.com](https://colab.research.google.com) → File → Upload Notebook → upload `IISc_RAG_May2026_project.ipynb`

### 2. Get a Free API Key
1. Visit [openrouter.ai](https://openrouter.ai)
2. Sign in with Gmail
3. Go to **Keys** → Create new key
4. Copy the key (starts with `sk-or-v1-...`)

### 3. Add API Key to Colab Secrets
1. Click the 🔑 icon in the left sidebar
2. Click **"Add new secret"**
3. Name: `api_key`
4. Value: paste your key
5. Toggle **Notebook access** ON

### 4. Run the Notebook
- Click **Runtime → Run All**
- Wait 2–3 minutes for packages to install (first time only)
- See the RAG pipeline output at the bottom ✅

---

## 📂 Project Structure

```
📦 rag-project
 ┣ 📓 IISc_RAG_May2026_project.ipynb   ← main notebook
 ┣ 📄 README.md                         ← you are here
 ┗ 📄 .gitignore                        ← keeps api_key.env safe
```

---

## 💭 Key Concepts Covered

| Concept | Explanation |
|---|---|
| Tokenization | Breaking text into sentences and words |
| POS Tagging | Identifying parts of speech (NOUN, VERB, etc.) |
| Embeddings | Representing text as vectors of numbers |
| Cosine Similarity | Measuring how close two vectors are |
| RAG Pipeline | Retrieve relevant chunks → Generate answer |

---

## 🧩 DIY Tasks Implemented

1. ✅ **Similarity Threshold** — rejects answers below 0.30 confidence
2. ✅ **Top-2 Retrieval** — captures answers spread across multiple chunks
3. ✅ **Full RAG Pipeline** — retrieval + prompt building + LLM generation

---

## 📸 Sample Output

```
[RAG] Query: What is needed to preserve nature?
[RAG] Retrieved 2 chunk(s). Sending to AI...

Answer: According to the retrieved context, sustainable practices need 
to be adopted globally to preserve the Amazon rainforest. Conservation 
efforts are currently underway, but more action is needed to protect 
this vital ecosystem for future generations.
```

---

## ⚠️ Important Notes

- **Never hardcode your API key** in the notebook
- Add `api_key.env` to `.gitignore` if running locally
- The free OpenRouter model may occasionally be slow — just retry

---

## 👨‍💻 Author

Built during the **IISc AI/ML Workshop, May 2026**  
Indian Institute of Science, Bengaluru

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).
