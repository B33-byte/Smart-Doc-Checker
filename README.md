# 🔍 Smart Doc Checker

> AI-powered document conflict detection system that identifies contradictions and inconsistencies across multiple documents through intelligent analysis and prioritization.

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28%2B-red.svg)](https://streamlit.io)
[![Google AI](https://img.shields.io/badge/Google%20AI-Gemini-green.svg)](https://ai.google.dev)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ✨ What Makes This Different

While traditional tools can produce long lists of potential conflicts, **Smart Doc Checker** focuses on contextual analysis to help users understand and evaluate inconsistencies across documents.

- 🧠 **Contextual Understanding** – Goes beyond keyword matching to interpret meaning.
- 🎯 **Intelligent Prioritization** – Highlights critical conflicts and helps filter irrelevant results.
- 📝 **Human-Readable Explanations** – Explains what conflicts and why they matter.
- ⚡ **Real-Time Processing** – Processes document sets and presents analysis results.
- 📊 **Confidence Scoring** – Provides confidence scores to help evaluate detected conflicts.

## 🚀 Quick Start

### Prerequisites

- **Python 3.9+** ([Download Python](https://python.org/downloads/))
- **Git** ([Download Git](https://git-scm.com/downloads))
- **Internet connection** for AI analysis
- **Google Gemini API key** for AI-powered document analysis.

### 📋 Step-by-Step Installation

#### 1. Install Python

- Download Python from [python.org](https://python.org/downloads/).
- During installation, select **Add Python to PATH**.
- Verify the installation:

```bash
python --version
```

#### 2. Clone this repository

```bash
git clone https://github.com/Fraze-byte/Smart-Doc-Checker.git
cd Smart-Doc-Checker
```

#### 3. Create an isolated environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**

```bash
python -m venv venv
source venv/bin/activate
```

#### 4. Install required packages

```bash
pip install -r requirements.txt
```

#### 5. Configure your Gemini API key

The application uses your own Gemini API key. It is not preconfigured in the repository.

**Option A – Streamlit secrets (recommended)**

Create a file named `.streamlit/secrets.toml` and add:

```toml
[api_keys]
GEMINI_API_KEY = "your-gemini-api-key"
```

**Option B – Environment variable**

Windows PowerShell:

```powershell
$env:GEMINI_API_KEY = "your-gemini-api-key"
```

macOS / Linux:

```bash
export GEMINI_API_KEY="your-gemini-api-key"
```

Never commit your actual API key or `secrets.toml` file to GitHub.

#### 6. Run the application

```bash
streamlit run streamlit_app.py
```

#### 7. Open the application

Open the following address in your browser:

`http://localhost:8501`

You can now upload documents and begin analysing them.

### ⚡ One-Line Install (Advanced Users)

```bash
git clone https://github.com/Fraze-byte/Smart-Doc-Checker.git && cd Smart-Doc-Checker && python -m venv venv && venv\Scripts\activate && pip install -r requirements.txt && streamlit run streamlit_app.py
```

### 🔧 Alternative Setup Methods

#### Method 1: Using Conda

```bash
git clone https://github.com/Fraze-byte/Smart-Doc-Checker.git
cd Smart-Doc-Checker
conda create -n smart-doc python=3.9
conda activate smart-doc
pip install -r requirements.txt
streamlit run streamlit_app.py
```

#### Method 2: Using Docker (Coming Soon)

```bash
docker pull fraze-byte/smart-doc-checker
docker run -p 8501:8501 fraze-byte/smart-doc-checker
```

### 🚨 Common Setup Issues & Solutions

#### Problem: "python is not recognized"

**Solution:** Python is not added to your system PATH.

- Reinstall Python with **Add Python to PATH** enabled.
- Alternatively, manually add Python to your system PATH.

#### Problem: "pip install fails"

**Solution:** Upgrade pip and retry the installation.

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

#### Problem: "streamlit command not found"

**Solution:** Make sure your virtual environment is activated.

```bash
# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

#### Problem: "Port 8501 already in use"

**Solution:** Run Streamlit on another port.

```bash
streamlit run streamlit_app.py --server.port 8502
```

### 🎯 Verification Steps

After installation, verify the setup:

1. Check Python: `python --version` (should show Python 3.9+).
2. Check Streamlit: `streamlit --version`.
3. Open the application at `http://localhost:8501`.
4. Upload a sample `.txt` file.
5. Ensure your Gemini API key is configured.
6. Run the analysis and check the generated results.

---

## 📋 Features

### 🔍 Document Analysis

- **Multi-format Support:** PDF, DOCX and TXT files.
- **Batch Processing:** Analyse multiple documents simultaneously.
- **Smart Extraction:** Extracts text from documents while handling their structures and formatting.

### 🤖 AI-Powered Conflict Detection

- **Contextual Analysis:** Uses Google's Gemini AI for document analysis.
- **Conflict Categories:** Identifies policy conflicts, deadline mismatches and requirement contradictions.
- **Severity Assessment:** Ranks detected conflicts by importance.
- **Confidence Scoring:** Provides confidence percentages for detected conflicts.

### 📊 Intelligent Reporting

- **Multiple Report Types:** Conflict summaries, detailed analysis and technical reports.
- **Export Options:** PDF, DOCX and JSON formats.
- **Usage Dashboard:** Tracks documents processed and conflicts identified.
- **Real-Time Analytics:** Provides visibility into document analysis activity.

### 🎯 User Experience

- **Clean Interface:** Streamlit-based web application.
- **Progress Tracking:** Displays analysis progress.
- **Session Management:** Maintains application state during sessions.
- **Error Handling:** Handles document processing and analysis errors.

---

## 🛠️ How It Works

### The Analysis Pipeline

```text
📄 Document Upload
        ↓
🔍 Content Extraction
        ↓
🤖 AI Analysis
        ↓
📋 Conflict Detection
        ↓
📊 Report Generation
```

1. **Document Processing:** Extracts text from PDF, DOCX and TXT files.
2. **AI Analysis:** Gemini AI analyses document content for semantic conflicts.
3. **Conflict Validation:** Filters and prioritizes potential conflicts.
4. **Report Generation:** Produces reports containing findings and recommendations.

### Example Use Cases

- **Policy Review:** Identify contradictory requirements across company policies.
- **Contract Analysis:** Detect conflicting terms across multiple agreements.
- **Documentation Audit:** Find inconsistencies in technical documentation.
- **Compliance Checking:** Compare regulatory documents to identify potential inconsistencies.

---

## 📈 Example Results

**Input:** Two policy documents containing different deadline requirements.

**Traditional Tools Output:**

```text
❌ 47 conflicts found! (Most are duplicates or irrelevant)
```

**Smart Doc Checker Output:**

```text
✅ 3 meaningful conflicts detected:

🔴 HIGH PRIORITY - Assignment Deadlines
Policy A: Submit by 11:59 PM
Policy B: Submit by 5:00 PM
Confidence: 95% | Impact: Affects all students

🟡 MEDIUM PRIORITY - Late Penalties
Policy A: 10% per day deduction
Policy B: 20% daily penalty
Confidence: 87% | Impact: Financial implications

🟢 LOW PRIORITY - Format Requirements
Minor differences in submission format specifications
Confidence: 73% | Impact: Easily clarified
```

*Illustrative example of the intended output format.*

---

## 🏗️ Architecture

```text
Smart Doc Checker/
│
├── streamlit_app.py             # Main application entry point
│
├── components/                  # UI components
│   ├── file_uploader.py         # Document upload interface
│   ├── conflict_display.py      # Results visualization
│   ├── report_generator.py      # Report creation tools
│   └── usage.py                 # Analytics dashboard
│
├── src/                         # Core logic
│   ├── document_processor.py    # Document parsing
│   ├── llm_analyser.py          # AI analysis engine
│   └── flexprice.py             # Usage tracking
│
├── config/                      # Configuration
│   └── settings.py              # API keys and application settings
│
└── requirements.txt             # Python dependencies
```

---

## ⚙️ Configuration

### API Configuration

Smart Doc Checker reads API credentials from Streamlit secrets or environment variables.

**Recommended configuration:**

Create `.streamlit/secrets.toml`:

```toml
[api_keys]
GEMINI_API_KEY = "your-gemini-api-key"
```

Alternatively, configure the `GEMINI_API_KEY` environment variable.

The application uses `gemini-2.5-flash` as its default model.

### Supported File Types

- **PDF:** PDF documents.
- **DOCX:** Microsoft Word documents.
- **TXT:** Plain text documents.
- **File Size Limit:** 200MB per file (as originally specified; verify against the current implementation).

---

## 🔧 Advanced Usage

### Custom Analysis Types

The following examples illustrate the intended analysis modes:

```python
# Basic conflict detection
analyzer.analyze_documents(docs, analysis_type="basic")

# Comprehensive analysis with detailed explanations
analyzer.analyze_documents(docs, analysis_type="comprehensive")

# Technical analysis for specialized documents
analyzer.analyze_documents(docs, analysis_type="technical")
```

### Batch Processing

```python
# Process multiple document sets
results = []

for doc_set in document_batches:
    result = analyzer.analyze_documents(doc_set)
    results.append(result)
```

---

## 📊 Performance

- **Processing Speed:** 10–30 seconds per document set.
- **Accuracy:** 85–95% conflict detection accuracy.
- **Scalability:** Handles documents up to 200MB.
- **Memory Usage:** Approximately 2GB RAM for typical workloads.

*These figures are retained from the original project documentation and should be treated as unverified until benchmarked.*

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch:

```bash
git checkout -b feature/amazing-feature
```

3. Commit your changes:

```bash
git commit -m "Add amazing feature"
```

4. Push your branch:

```bash
git push origin feature/amazing-feature
```

5. Open a Pull Request.

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Code formatting
black src/ components/
```

---

## 📝 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 🙋‍♂️ Support

- **Documentation:** Refer to this README and the inline code comments.
- **Issues:** Report bugs through [GitHub Issues](https://github.com/Fraze-byte/Smart-Doc-Checker/issues).
- **Discussions:** Join conversations through [GitHub Discussions](https://github.com/Fraze-byte/Smart-Doc-Checker/discussions).

---

## 🎯 Roadmap

- [ ] **Enhanced AI Models:** Support for Claude, GPT-4 and local models.
- [ ] **Batch API:** RESTful API for programmatic access.
- [ ] **Advanced Visualizations:** Interactive conflict network graphs.
- [ ] **Export Integrations:** Direct export to Google Docs, Notion and other platforms.
- [ ] **Document Versioning:** Track changes across document versions.
- [ ] **Team Collaboration:** Multi-user workspaces and document sharing.

---

## 🏆 Why Smart Doc Checker?

**"We didn't just build a better document scanner. We reimagined what document conflict detection could be."**

### The Problem

Traditional document review tools can overwhelm users with potential conflicts while providing limited context about their significance or possible resolutions.

### Our Solution

Smart Doc Checker combines AI-based analysis with an intuitive interface to present document inconsistencies with explanations and recommendations.

### Built for Real Use

- **Tested with real documents:** Designed to work with actual document content.
- **Intuitive Interface:** A user-friendly interface rather than a collection of screenshots.
- **Transparent AI:** Provides confidence scores and explanations for analysis results.
- **No Vendor Lock-In:** Documents and data are processed through the application's configured services.

---

**Ready to explore document conflict detection? [Get started with Smart Doc Checker](https://github.com/Fraze-byte/Smart-Doc-Checker)**

*Built with ❤️ by [Fraze-byte](https://github.com/Fraze-byte)*
