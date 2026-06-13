# 📄 RAG Chatbot with LangChain

A chatbot that answers questions **only** from a PDF you give it. If the answer
isn't in the document, it replies **"Not found in document"** instead of making
something up.

Built with the full pipeline: **load → split → embed → store → retrieve → generate**,
wired together with **LangChain**.

---

## 🧠 How it works (flow diagram)

```
                    ┌─────────────────────────────────────────────┐
                    │              INDEXING (once per PDF)          │
                    └─────────────────────────────────────────────┘

   📄 PDF ──▶ ① Load ──▶ ② Split ──▶ ③ Embed ──▶ ④ Store
            PyPDFLoader   Recursive    HuggingFace    FAISS
                          TextSplitter  Embeddings   (vector index)
                          (chunks)     (vectors)


                    ┌─────────────────────────────────────────────┐
                    │             ASKING (every question)           │
                    └─────────────────────────────────────────────┘

   ❓ Question ──▶ ⑤ Retrieve ──▶ ⑥ Generate ──▶ ✅ Answer + source pages
                  FAISS finds       LLM (Groq /      (or "Not found
                  top-k relevant    Gemini) answers   in document")
                  chunks            ONLY from chunks
                                    via strict prompt
```

**One-liner:** PDF → read → split → turn into vectors → index → on a question,
fetch the most relevant chunks → LLM answers only from those chunks → show the
answer with its source pages.

---

## 🧱 Stack

| Step | What it does | Tool / Library |
|------|--------------|----------------|
| ① Load | Read the PDF into text | `PyPDFLoader` (`pypdf`) |
| ② Split | Break text into chunks | `RecursiveCharacterTextSplitter` |
| ③ Embed | Turn chunks into vectors | `HuggingFaceEmbeddings` (sentence-transformers, **local & free**) |
| ④ Store | Build a searchable index | `FAISS` (local vector store) |
| ⑤ Retrieve + ⑥ Generate | Find chunks, answer from them | `RetrievalQA` chain |
| LLM | Generate the answer | Groq **or** Google Gemini (free tier) |
| Prompt | Stop hallucination | `PromptTemplate` (strict, context-only) |
| UI | Web chat interface | Streamlit |

The embedding model runs **locally** — no key needed, no OpenAI credits.
(It downloads ~80 MB on first run.)

---

## 📁 Project structure

| File | What it contains | Key libraries |
|------|------------------|---------------|
| `rag_chatbot.py` | Core RAG pipeline (load → split → embed → store → retrieve → generate) | LangChain, FAISS, sentence-transformers, Groq/Gemini |
| `app.py` | Streamlit web UI — upload a PDF and chat | streamlit |
| `make_sample_pdf.py` | Generates a sample notes PDF for testing (pure stdlib) | — |
| `test_questions.py` | Asks 5 questions to verify answers stay grounded | imports `rag_chatbot.py` |
| `requirements.txt` | All dependencies | — |
| `.env.example` | Template for your API key | — |

---

## ⚙️ Setup

**1. Install dependencies**
```bash
pip install -r requirements.txt
```

**2. Add a free API key** — pick ONE provider:
```bash
cp .env.example .env     # then edit .env and paste your key
```

| Provider | Get a free key | Notes |
|----------|----------------|-------|
| **Groq** (recommended) | https://console.groq.com/keys | Fast, generous free tier |
| **Google Gemini** | https://aistudio.google.com/app/apikey | Free tier |

---

## ▶️ Run

**Web UI (recommended):**
```bash
streamlit run app.py
```
Then upload a PDF in the sidebar and start asking.

**Command line:**
```bash
python rag_chatbot.py path/to/your_notes.pdf
```

**No PDF handy?** Generate a sample and try it:
```bash
python make_sample_pdf.py            # creates sample/notes.pdf
python rag_chatbot.py sample/notes.pdf
```

---

## 🛡️ How it avoids hallucinating

1. **Retrieval** — only the most relevant chunks from *your* PDF reach the LLM.
2. **Strict prompt** — the LLM is told to answer **only** from that context and to
   reply with the exact phrase `Not found in document` when it can't.
3. **`temperature=0`** — answers stay deterministic and grounded.

---

## ✅ Test (verify it's grounded)

```bash
python test_questions.py             # uses sample/notes.pdf
```

It asks 5 questions and checks the outcomes:

- **3 questions answerable from the PDF** → should answer correctly and cite source pages.
- **2 questions not in the PDF** (e.g. "What is the capital of France?") → should
  return **"Not found in document"**.
