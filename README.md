# TradingBot

TradingBot is an experimental Telegram bot for monitoring forex and cryptocurrency markets. It analyzes price data, applies technical filters, and sends signal notifications. It does not place trades or guarantee profitable results.

## Features

- Monitors EUR/USD, GBP/USD, USD/JPY, BTC/USDT, ETH/USDT, and SOL/USDT.
- Uses Yahoo Finance for forex data and Binance (through CCXT) for cryptocurrency data.
- Calculates pivot levels, SMA, RSI, MACD, and a volume ratio.
- Lets users configure filters and start or stop background scanning in Telegram.
- Stores signal history in SQLite and displays outcome statistics.
- Includes an optional Random Forest classifier trained on available labeled data.

The repository contains two versions: `bot.py` is a basic forex signal bot; `bot_6_0.py` is the more advanced scanner described above.

## Run locally

1. Create a Telegram bot with [BotFather](https://t.me/BotFather).
2. Create a virtual environment and install the dependencies:

   ```bash
   python -m venv .venv
   python -m pip install pyTelegramBotAPI yfinance pandas ccxt numpy scikit-learn
   ```

3. Set the `BOT_TOKEN` environment variable. For example, in PowerShell:

   ```powershell
   $env:BOT_TOKEN = "your-token"
   ```

4. Run `python bot.py`. To run `bot_6_0.py`, first change its token assignment to `BOT_TOKEN = os.getenv("BOT_TOKEN")`, then run `python bot_6_0.py`.
5. Open the bot in Telegram and send `/start`.

Never commit a bot token to Git. The advanced bot uses a local `trades.db` file and reads `knowledge_base.json` for optional model training. The current `requirements.txt` does not list every dependency of `bot_6_0.py`; use the installation command above for that version.

## Disclaimer

This is a portfolio and learning project. Signal quality and reported win rate have not been independently validated. Market data and API behavior may change.
