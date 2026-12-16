# ⚡ Quick Start Guide

## 🎯 Get Running in a Few Steps

**New to coding? No problem!** Follow these steps to set up and run Smart Doc Checker.

### Step 1: Install Python (if needed)

1. Go to [python.org/downloads](https://python.org/downloads).
2. Download the latest compatible Python version (3.9 or newer).
3. Run the installer.
4. **IMPORTANT:** Check ✅ "Add Python to PATH".
5. Complete the installation.

Verify the installation:

```bash
python --version
```

### Step 2: Download Smart Doc Checker

**Option A – Using Git (recommended):**

```bash
git clone https://github.com/Fraze-byte/Smart-Doc-Checker.git
cd Smart-Doc-Checker
```

**Option B – Manual Download:**

1. Visit the [Smart Doc Checker repository](https://github.com/Fraze-byte/Smart-Doc-Checker).
2. Click the green **Code** button.
3. Select **Download ZIP**.
4. Extract the downloaded ZIP file.

### Step 3: Open Terminal / Command Prompt

- **Windows:** Open Command Prompt or PowerShell.
- **macOS:** Open Terminal.
- **Linux:** Open your terminal.

### Step 4: Navigate to the Project

If you haven't already entered the project directory:

```bash
cd Smart-Doc-Checker
```

*Replace the path if you extracted the project into a different location.*

### Step 5: Set Up the Environment

Create a virtual environment:

```bash
python -m venv venv
```

**Activate it:**

Windows:

```bash
venv\Scripts\activate
```

macOS / Linux:

```bash
source venv/bin/activate
```

### Step 6: Install Required Packages

```bash
pip install -r requirements.txt
```

This installs the Python dependencies required by the application.

### Step 7: Configure Your Gemini API Key

Smart Doc Checker requires your own Google Gemini API key for AI-powered document analysis.

1. Visit [Google AI Studio](https://aistudio.google.com/apikey).
2. Generate your Gemini API key.
3. Inside the project directory, open the `.streamlit` folder.
4. Create a file named `secrets.toml`.
5. Add the following configuration:

```toml
[api_keys]
GEMINI_API_KEY = "your-gemini-api-key"
```

Replace the placeholder with your actual API key.

**Important:** Never share your API key or upload `secrets.toml` to GitHub.

### Step 8: Launch the Application

```bash
streamlit run streamlit_app.py
```

### Step 9: Use the App!

1. Open `http://localhost:8501` in your browser.
2. Upload your documents (PDF, Word or text files).
3. Select your preferred analysis options.
4. Click **Analyze Documents**.
5. Review the detected conflicts and generated results. ✨

---

## 🆘 Something Not Working?

### "python is not recognized"

- Make sure Python is installed.
- Verify that **Add Python to PATH** was selected during installation.
- Restart your terminal after installing Python.

### "No such file or directory"

- Make sure you're in the correct project directory.
- Use `dir` (Windows) or `ls` (macOS / Linux) to inspect the folder.
- Check that `streamlit_app.py` is present.

### "Port 8501 is already in use"

Try launching the application on another port:

```bash
streamlit run streamlit_app.py --server.port 8502
```

Then open `http://localhost:8502`.

### App loads but analysis fails

- Check that your Gemini API key is configured correctly.
- Make sure your internet connection is working.
- Verify that your API key is active.
- Try uploading a simple text file first.

### Still stuck?

- Check the detailed [Installation Guide](INSTALLATION.md).
- Report the issue through [GitHub Issues](https://github.com/Fraze-byte/Smart-Doc-Checker/issues).

---

## 🎉 Success!

If you can upload documents and view conflict analysis results, congratulations!

You're now ready to:

- Analyse documents for potential conflicts.
- Review detected inconsistencies.
- Generate reports.
- Explore the application's document analysis workflow.

**Next:** Check out the full [README](README.md) to learn more about Smart Doc Checker's features.

---

*Difficulty: Beginner | Requirements: Python, Git, internet connection and a Gemini API key*
