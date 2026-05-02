#  AI Research Assistant (LangGraph + Multi-Tool Agent)

##  Overview

AI Research Assistant is an intelligent multi-tool chatbot built using LangGraph and LangChain that provides **accurate, real-time, and knowledge-based answers**.

The system intelligently decides whether to:

* Search the web 🌐
* Fetch research papers 📄
* Retrieve general knowledge 📚
* Or respond directly 💬

---

##  Features

* 🌐 **Web Search (Tavily)**
  Retrieves latest news and real-time information

* 📄 **Research Paper Retrieval (arXiv)**
  Fetches academic papers and summaries

* 📚 **Knowledge Retrieval (Wikipedia)**
  Provides reliable general information

* 🧠 **Smart Routing (LangGraph)**
  Automatically decides which tool to use

* 🔁 **Dynamic Tool Calling**
  LLM selects tools based on user query

* 📊 **Graph-Based Workflow**
  Built using LangGraph nodes and conditional edges

---

## 🏗️ Architecture

```
User Query
    ↓
LLM (Decision Node)
    ↓
 ┌───────────────┬───────────────┬───────────────┐
 │               │               │
Tavily        arXiv        Wikipedia
 │               │               │
 └───────────────┴───────────────┘
              ↓
            LLM
              ↓
          Response
```

---

## 🛠️ Tech Stack

* **LangChain** – LLM orchestration
* **LangGraph** – Agent workflow & routing
* **Tavily API** – Web search
* **arXiv API** – Research papers
* **Wikipedia Tool** – General knowledge
* **Python** – Core implementation

---

## ⚙️ Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/your-username/ai-research-assistant.git
cd ai-research-assistant
```

---

### 2. Create Virtual Environment

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Add API Keys

Create a `.env` file:

```
TAVILY_API_KEY=your_tavily_key
GROQ_API_KEY=your_groq_key
```

---

### 5. Run the Project

```bash
python app.py
```

---

##  Example Queries

* "Latest AI news" → 🌐 Tavily
* "Explain neural networks" → 📚 Wikipedia
* "Find research papers on LLMs" → 📄 arXiv
* "Tell me about arXiv paper 1706.10033" → 📄 arXiv

---

##  How It Works

1. User sends query
2. LLM analyzes intent
3. Routes request:

   * Tavily → real-time info
   * arXiv → research papers
   * Wikipedia → general knowledge
4. Tool executes
5. LLM generates final response

---

##  Future Improvements

* Add memory (conversation history)
* Add RAG (chat with PDF)
* Build UI (Streamlit / React)
* Add more tools (calculator, database)

---

##  Acknowledgements

* LangChain & LangGraph ecosystem
* Tavily for search API
* arXiv for research data
* Wikipedia for knowledge base

---

## 📬 Contact

Feel free to connect for collaboration or feedback!
