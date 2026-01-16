# FraudGuard

AI-Powered Insurance Fraud Detection Platform

## Overview

FraudGuard is an intelligent platform designed to help insurance companies detect fraudulent claims efficiently. It combines AI-powered document analysis with real-time risk scoring to streamline the fraud detection process.

## Features

- **Smart Claims Dashboard** - Centralized hub for agents to track active, flagged, and resolved claims with automated risk scoring
- **AI-Powered Analysis** - LlamaIndex + Groq LLM analyzes claim documents, extracting insights and detecting anomalies using RAG
- **Real-Time Risk Scoring** - Automated fraud probability assessment with visual indicators
- **Interactive AI Assistant** - GPT-4o powered chatbot for real-time query resolution and investigative support

## Tech Stack

### Backend
- Python
- Streamlit
- Selenium (Web Scraping)
- REST APIs

### Frontend
- React.js
- Tailwind CSS
- React Router

### AI/ML
- GPT-4o (OnDemand.io)
- Groq LLM
- LlamaIndex (RAG)
- HuggingFace Embeddings

### Storage
- Vector Store (Embeddings)
- Document Store

## Project Structure

```
├── StockXpert/
│   ├── frontend/           # React frontend application
│   │   ├── src/
│   │   │   ├── components/ # React components
│   │   │   ├── App.js      # Main app router
│   │   │   └── index.js    # Entry point
│   │   ├── public/
│   │   └── package.json
│   ├── financial_buddy.py  # AI chatbot using OnDemand.io API
│   ├── insights.py         # Stock analysis with LlamaIndex
│   ├── requirements.txt    # Python dependencies
│   ├── storage_mini/       # Vector and document stores
│   └── temp_files/         # Scraped data cache
├── FraudGuard_Presentation.html
├── FraudGuard_Presentation.pdf
└── README.md
```

## Installation

### Backend Setup

```bash
cd StockXpert
pip install -r requirements.txt
```

### Frontend Setup

```bash
cd StockXpert/frontend
npm install
npm start
```

### Running the AI Assistant

```bash
cd StockXpert
streamlit run financial_buddy.py
```

### Running Stock Insights

```bash
cd StockXpert
streamlit run insights.py
```

## Usage

1. **Start the Frontend** - Run the React app to access the claims dashboard
2. **Submit Claims** - Use the claim form to submit insurance claims
3. **AI Analysis** - The system automatically analyzes documents and assigns risk scores
4. **Agent Review** - Investigators review flagged claims with AI-assisted insights

## Use Case Flow

```
Claim Submission → AI Document Analysis → Risk Assessment → Agent Review → Decision
```

## License

MIT License
