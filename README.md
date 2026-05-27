
# Teacher AI OMR

AI OMR + Bloom Analytics + Parent Report + LXP Connector + AI Question Generator

## Features
- OMR Answer Sheet PDF Generator
- AI Grading
- Bloom Analytics
- Gemini + ChatGPT Recommendation
- Parent Feedback PDF
- LXP Auto Fill Extension
- AI Question Generator
- Word Export (.docx)

## Install
```bash
pip install -r requirements.txt
```

## Run
```bash
streamlit run app.py
```

## Streamlit Deploy
1. Upload to GitHub
2. Open Streamlit Cloud
3. Connect GitHub repo
4. Select app.py
5. Add Secrets:
- OPENAI_API_KEY
- GEMINI_API_KEY

## Secrets.toml
```toml
OPENAI_API_KEY="YOUR_KEY"
GEMINI_API_KEY="YOUR_KEY"
```
