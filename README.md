# QuantSight AI Pro

> Institutional-grade AI trading analytics platform combining ensemble machine learning, deep learning, and sentiment analysis for intelligent market signal generation.

## 🚀 Overview
QuantSight AI Pro is a sophisticated trading intelligence system designed to bridge the gap between retail trading and institutional-grade quant analysis. By synthesizing technical indicators, price action patterns, and real-world sentiment, it provides a high-fidelity "second opinion" on market direction.

## 🎯 What It Does
- **Multi-Model Consensus**: Predicts stock trend direction (Bullish/Bearish) using a weighted ensemble of 7 specialized AI models.
- **Explainable AI (XAI)**: Generates human-readable, data-driven explanations for every signal, covering 10 distinct quantitative categories.
- **Institutional Market Scanner**: Scans 500+ symbols (S&P 500) to surface high-probability "Buy" and "Risk" opportunities.
- **Risk Management**: Automatically calculates institutional-grade stop-loss, take-profit, and volatility-adjusted risk metrics.
- **Sentiment Intelligence**: Analyzes financial news headlines in real-time using FinBERT (Financial Bidirectional Encoder Representations from Transformers).

## 🏗️ Architecture
- **Frontend**: Next.js 14, React, Tailwind CSS, Recharts, Framer Motion
- **Backend**: FastAPI (Python), Redis (Caching), SQLAlchemy (Persistence)
- **ML Stack**: TensorFlow/Keras, XGBoost, Scikit-learn, HuggingFace Transformers
- **Data**: yfinance API with a custom 31-indicator feature engineering pipeline

## 🧠 AI Model Ensemble
| Model | Type | Purpose |
| :--- | :--- | :--- |
| **Random Forest** | Ensemble | Robust baseline for tabular technical analysis |
| **XGBoost** | Boosting | Advanced gradient boosting for statistical pattern detection |
| **LSTM** | Deep Learning | Captures long-range temporal dependencies in price sequences |
| **GRU** | Deep Learning | Specialized in modeling volatility clustering and mean reversion |
| **CNN** | Deep Learning | Extracts spatial features from price "images" (Time-Series) |
| **Transformer** | Deep Learning | Uses multi-head attention to map complex asset correlations |
| **FinBERT** | NLP | State-of-the-art financial sentiment analysis from news |

## 🔍 Signal Explanation Engine
Every prediction includes a comprehensive 10-point quantitative audit:
- **Trend**: Alignment with major SMAs (20, 50, 200).
- **Momentum**: RSI, MACD Histogram slope, and rate of change.
- **Volatility**: ATR-based range analysis and Bollinger Band expansion.
- **MACD**: Signal line crossovers and convergence metrics.
- **Price Action**: Candlestick patterns (e.g., Engulfing, NR7) and Heikin-Ashi trends.
- **Volume**: Relative volume against 20-day averages.
- **Relative Strength**: Outperformance/Underperformance metrics vs. SPY.
- **Sentiment**: Bullish/Bearish news scores derived via FinBERT.
- **Model Consensus**: Detailed breakdown of individual model confidence levels.
- **Risk Factors**: Critical invalidation levels and volatility guards.

## 🛠️ Quick Start

### 1. Backend Setup
```bash
cd backend
# Create and activate virtual environment recommended
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 2. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### 3. Usage
Navigate to `http://localhost:3000`. Create a test account, enter a ticker (e.g., `NVDA`), and run a **Full Ensemble Prediction**.

## ⚙️ Environment Variables (.env)
Create a `.env` file in the `backend` directory:
```env
DATABASE_URL=sqlite:///./quantsight.db
SECRET_KEY=your_audit_secret_key_here
REDIS_URL=redis://localhost:6379
# Optional: HuggingFace Token if using private models
# HF_TOKEN=your_token
```

---
*Disclaimer: QuantSight AI Pro is an AI-driven tool for information purposes only. Trading involves risk.*
