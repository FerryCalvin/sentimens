# SentimenID — Multi-Domain Indonesian Social Media Sentiment Classifier

> **Model**: `BertForSequenceClassification` (`indobert-base-p1`) · **Classes**: Positive, Negative, Neutral

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

---

## Overview

SentimenID classifies Indonesian social media text (single input, CSV batch, or live scraping) using **IndoBERT** fine-tuned with a **Multi-Domain** strategy across three distinct domain datasets to handle slang, code-mixing, and formal Indonesian.

## System Architecture

```text
Browser
   │
   ▼
Flask App (Port 5000)          ←→    FastAPI Scraper (Port 8000)
  - Single Text Analysis               - Playwright Browser
  - Batch CSV Processing               - POST /scrape
  - Visual Dashboard
  - IndoBERT Inference
```

## Features

- **Single Text Analysis**: Instant sentiment label + confidence score.
- **Batch CSV**: Upload CSV datasets, run bulk inference, and export results.
- **Live Scraping**: Fetch social/web content via the FastAPI Playwright microservice and analyze in real time.
- **Visual Dashboard**: Line charts, pie charts, word clouds, and result tables.

## Getting Started

```powershell
git clone https://github.com/FerryCalvin/sentimens.git
cd sentimens
python -m venv venv
venv\Scripts\activate

# Install Flask app & scraper dependencies
pip install -r requirements.txt
pip install -r scraper/requirements.txt
playwright install chromium
```

Ensure `models/` contains `config.json`, `model.safetensors`, `tokenizer.json`, and `tokenizer_config.json`.

### Run Locally

```powershell
# Quick launch (Windows — starts both Flask :5000 and FastAPI :8000)
.\run_all.bat

# Or run separately:
python app.py          # Terminal 1 (http://localhost:5000)
cd scraper && python main.py  # Terminal 2 (http://localhost:8000/docs)
```

## License

This project is licensed under the [MIT License](LICENSE).
