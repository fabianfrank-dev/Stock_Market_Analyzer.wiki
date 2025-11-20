# Development Setup

This guide explains how to set up the project for development and start contributing.

---

## 🔧 Requirements

- Python 3.9 or newer
- pip installed
- Recommended: Virtual environment (`venv`) to isolate dependencies
- Git for version control

---

## 📥 Clone Repository

```bash
git clone https://github.com/fabianfrank-ai/Stock_Market_Analyzer.git
cd Stock_Market_Analyzer
```

## 🛜 Create virtual environment(optional)
```bash
python -m venv venv
source venv/bin/activate  # Linux / macOS
venv\Scripts\activate     # Windows
```

## 📦 Install dependencies
```bash
pip install -r requirements.txt
```

## ▶️ Run the application 

```bash 
streamlit run stock_crypto/main.py
```

## Note
If you encounter issues you can use the web-link as well: https://mainpy-ha8s7cwyirhspxlutcnpbv.streamlit.app

# 🌿 Recommended Workflow 
## Branching Strategy
main → stable branch, production-ready code <br>
feature/<name> → new features<br>
fix/<name> → bug fixes<br>
docs/<name> → documentation updates<br>
## Commit Messages<br>
Use clear, structured commit messages. <br>

## Merge Requests / Pull Requests
Develop on feature/fix branches<br>
Open a merge request or pull request to main<br>
Include description of changes and references to related issues if any<br>

## Notes for Developers
Always start the Streamlit app from main.py to ensure correct module loading.<br>
Keep code modular: changes in core, GUI, or data should not break unrelated components.<br>
Use /data_saved for testing with historical or example data.<br>
Follow PEP8 coding conventions and include comments with references to official documentation where applicable.<br>