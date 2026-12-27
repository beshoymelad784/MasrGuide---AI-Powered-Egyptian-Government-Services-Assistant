# 🚀 [Tips Hindawi](https://www.tipshindawi.com/) Challenge (Nov–Dec) 2026

> 🏆 This repository is my official submission for the [ **Tips Hindawi** ](https://www.tipshindawi.com/) **Challenge (Nov–Dec) 2026**.

## 👤 Participant

| Field            | Value                                |
| ---------------- | ------------------------------------ |
| Full Name        | Beshoy Melad Shoukry                         |
| Project Name     | Egyptian Government Services AI Assistant (Hybrid RAG) |
| GitHub Username  | [@beshoymelad784](https://github.com/beshoymelad784) |
| Challenge Batch  | Nov–Dec 2026                         |
| Training Program | Large Language Models (LLMs) Program |
| Organization     | [**Edrak for Ai**](https://edrak4ai.com/en)                         |

---

# 📖 Project Overview

An AI-powered Arabic assistant designed to guide Egyptian citizens through government services—such as social housing, national ID cards, passports, driving licenses, and railway tickets—in both Modern Standard Arabic and Egyptian colloquial dialect. The system combines a local **ChromaDB** vector database with a **Two-Tier Live Web Search** pipeline (`official .gov.eg portals` first, followed by general web fallback) and uses **`Qwen2.5-7B-Instruct`** (4-bit quantized) with structured JSON output parsing to deliver verified eligibility conditions, required documents, ordered application steps, expected fees, official links, and important notes.

---

# ✨ Features

* **Hybrid RAG & Two-Tier Live Search:** Queries a local ChromaDB knowledge base of core Egyptian government services first, and dynamically fetches live content from official `.gov.eg` portals (falling back to general web search when needed).
* **Colloquial Egyptian Arabic Support:** Automatically rewrites informal Egyptian Arabic questions (e.g., mapping local slang like "قطر" to Egyptian Railways) into clean Arabic search keywords for higher retrieval accuracy.
* **Domain Guardrail & Action Mismatch Protection:** Filters out off-topic queries and detects mismatches between requested actions (e.g., *renewal* vs. *first-time issuance*) to prevent hallucinated requirements.
* **Structured Output Parsing:** Uses LangChain's `StructuredOutputParser` and `ResponseSchema` to enforce consistent JSON output with 7 standardized fields: service name, eligibility requirements, required documents, application steps, expected fees, official application link, and important notes.
* **Interactive Local Web Interface Ready:** Tested in Google Colab (T4 GPU) with 4-bit NF4 quantization for efficient, cost-free inference.

---

# 🛠️ Technologies Used

* **LLM:** `Qwen/Qwen2.5-7B-Instruct` (4-bit quantized via `bitsandbytes`)
* **Embeddings:** `intfloat/multilingual-e5-small`
* **Orchestration & Parsing:** LangChain (`langchain-core`, `langchain-huggingface`, `langchain-chroma`, `StructuredOutputParser`)
* **Vector Database:** ChromaDB
* **Live Web Search & Scraping:** DuckDuckGo Search (`ddgs`), `requests`, `BeautifulSoup4`
* **Environment:** Python 3, PyTorch, Hugging Face `transformers`, Google Colab (T4 GPU)

---

# ⚙️ Installation

1. **Open the Notebook in Google Colab:**
   Upload `Copy_of_Hindawi_Final_project.ipynb` to Google Colab.
2. **Enable GPU Acceleration:**
   Go to **Runtime → Change runtime type → Hardware accelerator → T4 GPU**.
3. **Install Dependencies:**
   Run the installation cell at the top of the notebook to install:
   ```bash
   pip install -q transformers accelerate bitsandbytes langchain-core langchain-huggingface langchain-chroma chromadb sentence-transformers ddgs beautifulsoup4 requests