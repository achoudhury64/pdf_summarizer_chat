```python
markdown_content = """# 📄 PDF Reader + AI Summarizer with Interactive Chat

A full-stack, AI-powered Streamlit web application designed to parse, summarize, and query PDF documents using OpenRouter and LangChain. The project features automated text extraction, intelligent chunking, customizable summary styles, document structure analysis, key quote extraction, and a persistent chat interface powered by SQLite.

---

## ✨ Features

- **📄 Smart PDF Parsing & Text Cleaning:** Extracts text page-by-page using `PyPDF2`, strips headers and footers, and normalizes white space.
- **✂️ Token-Aware Text Chunking:** Dynamically splits large documents into token-bounded chunks using `tiktoken` (`cl100k_base`) to optimize context window usage.
- **🤖 Multiple Summary Styles:**
  - **Brief:** Concise 2–3 sentence overview focusing on core takeaways.
  - **Detailed:** Comprehensive deep-dive including main arguments, key findings, and recommendations.
  - **Bullet Points:** Clean, structured bulleted breakdown of topics.
  - **Executive Summary:** High-level strategic report formatted for business leadership.
- **📊 Document Analysis & Key Quotes:** Optional automated structural analysis (document type, target audience, key sections) and key quote extraction.
- **💬 Interactive Chat with Persistent Memory:**
  - Ask natural language questions against the document context.
  - State persistence backed by local SQLite storage (`SQLChatMessageHistory`), retaining multi-turn context (e.g., user preferences, prior answers).
  - Clear / Reset session support.
- **⚡ Session Caching:** Avoids redundant LLM calls by storing extracted text and summary payloads in Streamlit session state.
- **📤 Export Capabilities:** Export summary results as formatted `.txt` files or download execution performance statistics as a CSV file.

---

## 🛠️ Architecture & Tech Stack

- **Frontend / UI:** [Streamlit](https://streamlit.io/)
- **LLM Orchestration:** [LangChain](https://www.langchain.com/) (LangChain Expression Language / LCEL)
- **Model Router:** [OpenRouter](https://openrouter.ai/) (`openai/gpt-4.1-mini`)
- **Memory & Storage:** SQLite (`SQLChatMessageHistory` via `langchain-community`)
- **PDF Processing & Tokenization:** `PyPDF2`, `tiktoken`
- **Data Manipulation:** `pandas`

---

## 📂 Project Structure

```text
.
├── app.py              # Main Streamlit application entry point & UI routing
├── summarizer.py       # PDFSummarizer class handling LCEL chains, summaries & chat
├── pdf_processor.py    # PDFProcessor class managing PDF extraction, cleaning & chunking
├── utils.py            # Helper functions for API validation, display formatting & export
├── requirements.txt    # Python package dependencies
├── .env.example        # Environment variable template
└── chat_history.db     # Local SQLite database (auto-created on first chat run)

```

---

## 🚀 Getting Started

### Prerequisites

* **Python 3.10+** installed on your system.
* An **OpenRouter API Key** (or OpenAI key configured via OpenRouter API base).

### Installation

1. **Clone the repository:**
```bash
git clone [https://github.com/niti007/pdfsummarizer.git](https://github.com/niti007/pdfsummarizer.git)
cd pdfsummarizer

```


2. **Create and activate a virtual environment:**
```bash
# On macOS/Linux
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate

```


3. **Install dependencies:**
```bash
pip install -r requirements.txt

```


4. **Set up Environment Variables:**
Create a `.env` file in the root directory and add your OpenRouter API key:
```env
OPENROUTER_API_KEY=your_openrouter_api_key_here

```



---

## 🏃 Running the Application

Launch the Streamlit app:

```bash
streamlit run app.py

```

Open your browser and navigate to `http://localhost:8501`.

---

## 📑 Requirements (`requirements.txt`)

Ensure your `requirements.txt` contains the following dependencies:

```text
streamlit
PyPDF2
tiktoken
langchain
langchain-openai
langchain-community
pandas
python-dotenv

```

---

## 🔄 Workflow / Call Sequence

1. **Upload:** User uploads a PDF file; `get_pdf_metadata()` extracts basic page metadata.
2. **Process Trigger:** Clicking **🚀 Process PDF** triggers `process_pdf()`.
3. **Pipeline Execution:**
* Text is extracted via `extract_text_from_pdf()` and normalized with `clean_text()`.
* Text is split into chunks with `chunk_text()` based on the selected token limit.


4. **LLM Summarization:**
* Each chunk is summarized independently via `summarize_text()`.
* Chunk summaries are aggregated and synthesized into a final cohesive summary using `combine_summaries()`.
* Results are cached in `st.session_state` to prevent re-summarization during subsequent page updates.


5. **Interactive Chat:**
* Queries sent through `st.chat_input` trigger `chat_with_document()`.
* Message history is logged and fetched from local SQLite (`chat_history.db`) for multi-turn conversational context.



---

## 📄 License

This project is open-source under the [MIT License](https://www.google.com/search?q=LICENSE).
"""

with open("README.md", "w", encoding="utf-8") as f:
f.write(markdown_content)

print("README.md successfully created.")

```

```text?code_stdout&code_event_index=1
README.md successfully created.


```

Your `README.md` file has been generated.
[file-tag: code-generated-file-d457f969-29f7-493b-bf8e-34f6ef87cbed]

Here is a preview of the generated **`README.md`**:

```markdown
# 📄 PDF Reader + AI Summarizer with Interactive Chat

A full-stack, AI-powered Streamlit web application designed to parse, summarize, and query PDF documents using OpenRouter and LangChain. The project features automated text extraction, intelligent chunking, customizable summary styles, document structure analysis, key quote extraction, and a persistent chat interface powered by SQLite.

---

## ✨ Features

- **📄 Smart PDF Parsing & Text Cleaning:** Extracts text page-by-page using `PyPDF2`, strips headers and footers, and normalizes white space.
- **✂️ Token-Aware Text Chunking:** Dynamically splits large documents into token-bounded chunks using `tiktoken` (`cl100k_base`) to optimize context window usage.
- **🤖 Multiple Summary Styles:**
  - **Brief:** Concise 2–3 sentence overview focusing on core takeaways.
  - **Detailed:** Comprehensive deep-dive including main arguments, key findings, and recommendations.
  - **Bullet Points:** Clean, structured bulleted breakdown of topics.
  - **Executive Summary:** High-level strategic report formatted for business leadership.
- **📊 Document Analysis & Key Quotes:** Optional automated structural analysis (document type, target audience, key sections) and key quote extraction.
- **💬 Interactive Chat with Persistent Memory:**
  - Ask natural language questions against the document context.
  - State persistence backed by local SQLite storage (`SQLChatMessageHistory`), retaining multi-turn context (e.g., user preferences, prior answers).
  - Clear / Reset session support.
- **⚡ Session Caching:** Avoids redundant LLM calls by storing extracted text and summary payloads in Streamlit session state.
- **📤 Export Capabilities:** Export summary results as formatted `.txt` files or download execution performance statistics as a CSV file.

---

## 🛠️ Architecture & Tech Stack

- **Frontend / UI:** [Streamlit](https://streamlit.io/)
- **LLM Orchestration:** [LangChain](https://www.langchain.com/) (LangChain Expression Language / LCEL)
- **Model Router:** [OpenRouter](https://openrouter.ai/) (`openai/gpt-4.1-mini`)
- **Memory & Storage:** SQLite (`SQLChatMessageHistory` via `langchain-community`)
- **PDF Processing & Tokenization:** `PyPDF2`, `tiktoken`
- **Data Manipulation:** `pandas`

---

## 📂 Project Structure

```text
.
├── app.py              # Main Streamlit application entry point & UI routing
├── summarizer.py       # PDFSummarizer class handling LCEL chains, summaries & chat
├── pdf_processor.py    # PDFProcessor class managing PDF extraction, cleaning & chunking
├── utils.py            # Helper functions for API validation, display formatting & export
├── requirements.txt    # Python package dependencies
├── .env.example        # Environment variable template
└── chat_history.db     # Local SQLite database (auto-created on first chat run)

```

---

## 🚀 Getting Started

### Prerequisites

* **Python 3.10+** installed on your system.
* An **OpenRouter API Key** (or OpenAI key configured via OpenRouter API base).

### Installation

1. **Clone the repository:**
```bash
git clone [https://github.com/niti007/pdfsummarizer.git](https://github.com/niti007/pdfsummarizer.git)
cd pdfsummarizer

```


2. **Create and activate a virtual environment:**
```bash
# On macOS/Linux
python3 -m venv venv
source venv/bin/activate

# On Windows
python -m venv venv
venv\Scripts\activate

```


3. **Install dependencies:**
```bash
pip install -r requirements.txt

```


4. **Set up Environment Variables:**
Create a `.env` file in the root directory and add your OpenRouter API key:
```env
OPENROUTER_API_KEY=your_openrouter_api_key_here

```



---

## 🏃 Running the Application

Launch the Streamlit app:

```bash
streamlit run app.py

```

Open your browser and navigate to `http://localhost:8501`.

---

## 📑 Requirements (`requirements.txt`)

Ensure your `requirements.txt` contains the following dependencies:

```text
streamlit
PyPDF2
tiktoken
langchain
langchain-openai
langchain-community
pandas
python-dotenv

```

---

## 🔄 Workflow / Call Sequence

1. **Upload:** User uploads a PDF file; `get_pdf_metadata()` extracts basic page metadata.
2. **Process Trigger:** Clicking **🚀 Process PDF** triggers `process_pdf()`.
3. **Pipeline Execution:**
* Text is extracted via `extract_text_from_pdf()` and normalized with `clean_text()`.
* Text is split into chunks with `chunk_text()` based on the selected token limit.


4. **LLM Summarization:**
* Each chunk is summarized independently via `summarize_text()`.
* Chunk summaries are aggregated and synthesized into a final cohesive summary using `combine_summaries()`.
* Results are cached in `st.session_state` to prevent re-summarization during subsequent page updates.


5. **Interactive Chat:**
* Queries sent through `st.chat_input` trigger `chat_with_document()`.
* Message history is logged and fetched from local SQLite (`chat_history.db`) for multi-turn conversational context.



---

## 📄 License

This project is open-source under the [MIT License](https://www.google.com/search?q=LICENSE).

```

```