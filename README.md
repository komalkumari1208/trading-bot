# Binance Futures Testnet Trading Bot

## Features

- Place MARKET orders
- Place LIMIT orders
- BUY and SELL support
- Command Line Interface (CLI)
- Logging support
- Error handling and validation

---

## Technologies Used

- Python 3
- python-binance
- python-dotenv

---

## Setup Instructions

### 1. Clone Repository

git clone <repo_url>

### 2. Create Virtual Environment

python -m venv venv

### 3. Activate Environment

Windows:
venv\Scripts\activate

### 4. Install Dependencies

pip install -r requirements.txt

### 5. Add API Keys

Create `.env`

API_KEY=your_api_key
API_SECRET=your_secret_key

---

## Run MARKET Order

python -m bot.cli --symbol BTCUSDT --side BUY --type MARKET --quantity 0.001

---

## Run LIMIT Order

python -m bot.cli --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.001 --price 80000

---

## Project Structure

trading_bot/
│
├── bot/
├── logs/
├── README.md
├── requirements.txt
└── .env

---

## Author

Komal Kumari