# 🛠️ AI-Powered IT Troubleshooting Assistant Using RAG

An autonomous, production-ready IT Troubleshooting Assistant that diagnoses and resolves technical IT problems by automatically retrieving verified technical documentation from official sources (Microsoft Learn, Ubuntu Documentation, Python Docs, Git-SCM, PostgreSQL Docs, etc.) using Retrieval-Augmented Generation (RAG).

> **Core Highlight:** **No manual PDF document uploads required!** The system dynamically retrieves and indexes authoritative technical documentation online, generates embeddings locally using `nomic-embed-text`, stores reusable chunks in a persistent ChromaDB vector database, and synthesizes step-by-step troubleshooting solutions using Ollama and the Mistral LLM.

---

## 🎯 Key Capabilities

1. **Automatic Knowledge Retrieval (No Manual PDF Uploads)**
   - Automatically crawls and parses approved official documentation portals.
   - Enforces strict domain whitelisting to eliminate untrusted blogs or outdated forums.
   - Respects rate limits, timeouts, and robots conventions.
   - Displays direct source URLs and references with every solution.

2. **Local RAG Pipeline**
   - **Vector Database:** Local ChromaDB index (`data/chroma_db/`) with hash-based chunk deduplication.
   - **Embeddings:** High-dimensional dense vectors generated locally via `nomic-embed-text`.
   - **Generation:** Contextually grounded diagnostic reasoning with `mistral` via Ollama.
   - **Offline Seed Fallback:** 10 comprehensive verified troubleshooting guides pre-loaded to guarantee instant answers even when offline.

3. **Intelligent Question Handling**
   - Detects vague or incomplete problem descriptions and prompts the user for necessary technical details (operating system, exact error codes, application name).
   - Tailors resolution procedures specifically to the selected Operating System (Windows 11/10, Ubuntu Linux, macOS, or Cross-platform).

4. **Source-Based & Safe Guidance**
   - **Numbered Step-by-Step Instructions:** Sequenced logically from basic triage to advanced fixes.
   - **Technical Rationale:** Clearly explains *why* each step works under the hood.
   - **Proactive Safety Warnings:** Scans commands for potentially disruptive or destructive actions (e.g., `netsh int ip reset`, `git reset --hard`, modifying registry keys) and displays highlighted safety warnings.
   - **Zero Credential Harvesting:** Strictly forbids collecting passwords, tokens, or credentials.
   - **Administrative Escalation:** Suggests escalating to Tier-2/Tier-3 IT administrators when hardware or ISP uplinks fail.

5. **Supported Troubleshooting Categories**
   - 📶 Wi-Fi, Ethernet & Internet Connectivity
   - 🌐 DNS Resolution & Network Configuration
   - 💾 Windows Startup, 100% Disk Utilization & BSOD Triage
   - 📦 Software & Package Installation (APT, WinGet)
   - 🐍 Python, Pip & Virtual Environments (`ModuleNotFoundError`, `venv`)
   - 🌿 Git, GitHub, Merge Conflicts & Detached HEAD
   - 🗄️ Database Connection Failures (PostgreSQL, MySQL, SQLite)
   - 🖨️ Printer Offline Status & Print Spooler Recovery
   - 🔐 Login, Permissions & Account Lockouts
   - 💥 Application Crashes, Missing DLLs & Event Viewer Diagnostics

---

## 🏗️ Project Architecture

```
IT Troubleshoot Assistances/
│
├── app.py              # Streamlit web user interface
├── rag_pipeline.py     # RAG orchestrator, LLM prompt engineering, safety checks
├── retrieval.py        # Online documentation scraper, domain whitelist, seed knowledge
├── ingestion.py        # Text chunking, nomic-embed-text embeddings, ChromaDB storage
├── config.py           # Configuration settings, approved domains, models, safety rules
├── requirements.txt    # Python dependencies
├── README.md           # Documentation & Windows 11 setup guide
│
├── data/               # Persistent storage directory
│   ├── chroma_db/      # ChromaDB vector index
│   └── cache/          # Local cache directory
│
└── tests/              # Automated test suite
    ├── test_retrieval.py   # Domain whitelisting and seed retrieval tests
    ├── test_ingestion.py   # Chunking, metadata hashing, and vector store tests
    └── test_rag.py         # Clarification detection, safety scans, prompt tests
```

---

## 💻 Windows 11 Setup Guide (VS Code)

### Prerequisites

1. **Python 3.10+** (Tested on Python 3.12 64-bit).
2. **Ollama for Windows** (Download and install from [ollama.com](https://ollama.com)).
3. **Visual Studio Code** with the **Python** extension installed.

---

### Step 1: Clone or Open the Project in VS Code

Open VS Code, press `Ctrl + ~` to open the integrated PowerShell terminal, and navigate to the project directory:

```powershell
cd "c:\Users\muvva\OneDrive\Desktop\IT Troubleshoot Assistances"
```

---

### Step 2: Download the Required Ollama Models

Ensure Ollama is running in your Windows system tray, then run the following in PowerShell:

```powershell
# 1. Download the nomic-embed-text embedding model (~274 MB)
ollama pull nomic-embed-text

# 2. Download the Mistral 7B LLM (~4.4 GB)
ollama pull mistral

# Verify installed models
ollama list
```

---

### Step 3: Set Up Python Virtual Environment

Create and activate a dedicated virtual environment in PowerShell:

```powershell
# Create virtual environment
python -m venv .venv

# Activate virtual environment
.\.venv\Scripts\Activate.ps1
```

> **Tip:** If PowerShell displays an `Execution_Policies` restriction, run:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

---

### Step 4: Install Python Dependencies

Install all required packages from `requirements.txt`:

```powershell
pip install -r requirements.txt
```

---

### Step 5: Run Automated Tests

Run the test suite using `pytest` to verify retrieval, chunking, and safety scanners:

```powershell
pytest -v tests/
```

---

### Step 6: Launch the Streamlit Web Application

Start the web application:

```powershell
streamlit run app.py
```

The application will launch automatically in your browser at `http://localhost:8501`.

---

## 🚀 How It Works (Workflow)

```mermaid
flowchart TD
    A["User Submits Problem & Error Code"] --> B{"Vague or Incomplete?"}
    B -- Yes --> C["Ask User for Clarification (OS / Code / Tool)"]
    B -- No --> D["Query Local ChromaDB Vector Store"]
    D --> E{"Sufficient High-Confidence Chunks?"}
    E -- Yes --> H["Assemble Grounded Context"]
    E -- No --> F["Search Approved Portals (MS Learn, Ubuntu, Python Docs)"]
    F --> G["Clean HTML, Chunk & Index into ChromaDB"]
    G --> H
    H --> I["Mistral LLM Synthesizes Step-by-Step Resolution"]
    I --> J["Scan for Potentially Destructive Commands"]
    J --> K["Display Grounded Solution, Warnings & Official Source URLs"]
    K --> L["User Asks Multi-Turn Follow-Up Questions"]
```

1. **Input Submission:** The user describes their issue, optionally providing exact error codes and selecting their OS.
2. **Ambiguity Check:** If the description lacks technical substance (e.g. "not working"), the system asks focused clarifying questions.
3. **Semantic Retrieval:** ChromaDB searches existing indexed chunks generated by `nomic-embed-text`.
4. **Dynamic Web Crawling:** If local vector results are sparse, the system performs a live search restricted to approved domains (`site:learn.microsoft.com`, `site:docs.python.org`, etc.), extracts technical text with BeautifulSoup, chunks it, and indexes it into ChromaDB.
5. **Grounded Generation:** Mistral formulates an actionable, numbered solution explaining the technical reason for each step.
6. **Safety Review:** Any command that could cause data loss or system disruption triggers a visible warning banner.
7. **Transparent Citations:** The exact official documentation URLs and domains used in the answer are displayed in an expandable evidence panel.

---

## 🛡️ Safety & Data Privacy Principles

- **No Secret/Password Ingestion:** The assistant will never prompt for or store passwords, SSH private keys, API keys, or personal access tokens.
- **Untrusted Input Handling:** Web content fetched from external domains is treated strictly as reference documentation and never executed as dynamic code.
- **Approval for System Changes:** The assistant advises users to verify backups before executing commands that reset network interfaces, delete cache directories, or modify registry entries.
- **Official Documentation Only:** Third-party blogs, unverified code snippets, and ad-laden sites are completely excluded via strict domain whitelisting.

---

## 🤝 Troubleshooting the Assistant

| Issue | Root Cause | Resolution |
| :--- | :--- | :--- |
| **Ollama shows Offline** | Ollama background service is not running | Open the Start Menu, launch **Ollama**, or run `ollama serve` in a terminal. |
| **Model missing error** | `mistral` or `nomic-embed-text` not pulled | Run `ollama pull mistral` and `ollama pull nomic-embed-text`. |
| **No search results returned** | Device offline or search rate-limited | The built-in seed knowledge base automatically serves verified official guides as a fallback. |
| **PowerShell script execution error** | Default Windows script policy | Run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`. |

---

## 📜 License

Distributed under the MIT License. Official documentation content referenced remains the property of their respective documentation projects (Microsoft Corporation, Canonical Ltd., Python Software Foundation, Software Freedom Conservancy).
