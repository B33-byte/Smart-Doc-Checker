# Smart Doc Checker – Installation Guide

This guide explains how to set up, configure, and run Smart Doc Checker locally.

## 1. Prerequisites

Before installing the application, ensure you have:

- **Python 3.9 or later**
- **Git**
- An active internet connection
- A **Google Gemini API key** for AI-powered document analysis

You can download the prerequisites here:

- [Python](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)
- [Google AI Studio](https://aistudio.google.com/apikey) – Generate your Gemini API key.

Verify your installations:

```bash
python --version
git --version
```

On macOS/Linux, you may need to use `python3` instead of `python`.

## 2. Clone the Repository

Open your terminal or command prompt and run:

```bash
git clone https://github.com/Fraze-byte/Smart-Doc-Checker.git

cd Smart-Doc-Checker
```

## 3. Create a Virtual Environment

A virtual environment keeps the project's dependencies separate from other Python installations.

**Windows (Command Prompt):**

```cmd
python -m venv venv
venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv

source venv/bin/activate
```

After activation, your terminal should display `(venv)`.

## 4. Install Dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the project's dependencies:

```bash
pip install -r requirements.txt
```

This installs the packages listed in the repository's `requirements.txt`, including:

- Streamlit – Application interface
- Google Generative AI – Gemini integration
- python-docx, PyPDF2 and pdfplumber – Document processing
- Pandas and NumPy – Data processing
- Plotly – Visualizations
- Requests and python-dateutil – Utilities

Wait for installation to complete before proceeding.

## 5. Configure the Gemini API Key

Smart Doc Checker requires a Gemini API key for AI-powered document analysis.

**Important:** The repository does not contain a preconfigured API key. You must provide your own.

The application reads API credentials from Streamlit secrets or environment variables through `config/settings.py`.

### Option A: Streamlit Secrets (Recommended)

Create a folder named `.streamlit` in the project's root directory, if it does not already exist.

Inside it, create a file named:

```text
secrets.toml
```

Add the following configuration:

```toml
[api_keys]
GEMINI_API_KEY = "your-gemini-api-key"
```

Replace `your-gemini-api-key` with your actual key.

The resulting directory structure should look like this:

```text
Smart-Doc-Checker/
│
├── .streamlit/
│   └── secrets.toml
│
├── components/
├── config/
├── data/
├── src/
│
├── streamlit_app.py
├── requirements.txt
└── README.md
```

### Option B: Environment Variable

You can also provide your API key through an environment variable.

**Windows PowerShell:**

```powershell
$env:GEMINI_API_KEY = "your-gemini-api-key"
```

**Windows Command Prompt:**

```cmd
set GEMINI_API_KEY=your-gemini-api-key
```

**macOS / Linux:**

```bash
export GEMINI_API_KEY="your-gemini-api-key"
```

These environment variable settings apply to the current terminal session.

### Security Reminder

- Never upload your actual API key to GitHub.
- Do not hardcode API keys in Python source files.
- Do not commit `.streamlit/secrets.toml`.
- The repository's `.gitignore` already excludes this secrets file.

## 6. Run the Application

Ensure that your virtual environment is activated and that your API key is configured.

Start the application using:

```bash
streamlit run streamlit_app.py
```

Streamlit should start a local server and provide a browser address.

Open:

```text
http://localhost:8501
```

The Smart Doc Checker interface should now be accessible.

## 7. Verify the Installation

Use the following commands to check your setup.

**Check Python:**

```bash
python --version
```

**Check the active Python environment:**

Windows:

```cmd
where python
```

macOS / Linux:

```bash
which python
```

The active Python executable should point to your project's virtual environment.

**Check Streamlit:**

```bash
streamlit --version
```

**Check installed dependencies:**

```bash
pip list
```

**Launch the application:**

```bash
streamlit run streamlit_app.py
```

Once the interface loads:

1. Confirm that the application opens successfully.
2. Check the Gemini API status in the sidebar.
3. Upload supported documents.
4. Select the analysis options.
5. Run document analysis.
6. Verify that the results are displayed.

AI-powered analysis requires a valid Gemini API key.

## 8. Troubleshooting

### Python is not recognized

**Cause:** Python is not installed correctly or is missing from the system PATH.

**Solution:**

- Install Python from [python.org](https://www.python.org/downloads/).
- Enable the **Add Python to PATH** option during Windows installation.
- Restart your terminal and check:

```bash
python --version
```

### No module named 'streamlit'

**Cause:** Dependencies were not installed or the virtual environment is not activated.

**Solution:**

Activate the virtual environment and reinstall dependencies:

```bash
pip install -r requirements.txt
```

### Gemini API key not configured

**Cause:** The application cannot find a Gemini API key.

**Solution:**

1. Check that `.streamlit/secrets.toml` exists.
2. Verify that the file contains the `[api_keys]` section.
3. Check that `GEMINI_API_KEY` is spelled correctly.
4. Restart Streamlit after changing the configuration.

### Gemini API authentication or quota error

**Cause:** The API key may be invalid, restricted, or subject to quota limits.

**Solution:**

- Verify the key in Google AI Studio.
- Check your API usage and quota.
- Ensure that your internet connection allows access to Google's AI services.
- Replace the key if it has been revoked.

### Port 8501 is already in use

**Cause:** Another application is using Streamlit's default port.

**Solution:**

Run the application on another port:

```bash
streamlit run streamlit_app.py --server.port 8502
```

Open:

```text
http://localhost:8502
```

### PowerShell does not allow virtual environment activation

**Cause:** PowerShell's execution policy prevents running the activation script.

**Solution:**

For the current terminal session only, run:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment:

```powershell
.\venv\Scripts\Activate.ps1
```

## 9. Additional Information

### Default AI Model

The application is configured to use:

```text
gemini-2.5-flash
```

This is defined in `config/settings.py`.

### Application Entry Point

The main application is launched through:

```text
streamlit_app.py
```

### Dependency Management

Project dependencies are maintained in:

```text
requirements.txt
```

When new dependencies are introduced, update this file so other contributors can install them.

### Contributing to the Project

If you are contributing to Smart Doc Checker:

1. Clone the repository.
2. Set up your virtual environment.
3. Install the dependencies.
4. Configure your own Gemini API key.
5. Make your changes.
6. Test the application locally before pushing your changes.

---

## 10. Support

If you encounter problems during installation or execution:

- [GitHub Issues](https://github.com/Fraze-byte/Smart-Doc-Checker/issues)
- [GitHub Repository](https://github.com/Fraze-byte/Smart-Doc-Checker)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Google AI Documentation](https://ai.google.dev/gemini-api/docs)

---

**Smart Doc Checker**

*AI-powered document conflict detection and analysis.*