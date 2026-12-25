# NEPSE Agent

I was getting tired of opening NEPSE charts again and again to check prices, so I decided to build a Python script that does it for me.

It runs in the background, checks the market and sends me messages on Telegram if it finds a stock worth looking into. It doesn't buy or sell anything. It just gives me an idea, and I make the final decision.

I'm still learning about both AI and the stock market, so please don't blindly follow the signals. I haven't backtested this yet, and the AI can be wrong. Don't invest money you can't afford to lose.

## How it works

Every few minutes during market hours, the script:

1. Fetches live stock prices, floorsheet data and some recent news.
2. Calculates RSI, MACD, Bollinger Bands and moving averages.
3. Sends the data to three AI models. Each one looks at a different part of the market:
   - **DeepSeek** – charts and technical indicators.
   - **Gemini** – fundamentals and the overall economy.
   - **Groq** – market sentiment and broker activity.
4. If at least two models agree on a stock, I get a Telegram message with the entry price, target, stop-loss and why they picked it.

From there, I can reply with `APPROVE` or `REJECT` followed by the trade ID.

If I approve it, the script starts tracking the position and lets me know when the price reaches the target or stop-loss. Once I sell, I send `SOLD SYMBOL` and it stops tracking that position.

It also sends me a morning briefing, an end-of-day summary and a weekly recap.

## Why I made it for NEPSE

Most of the trading bots I came across were made for US markets. NEPSE has a different trading schedule and settlement system, so I added those rules into the script.

- Market days are Sunday to Thursday.
- Friday and Saturday are off.
- Pre-open runs from 10:45 to 11:00 AM.
- Regular trading runs from 11:00 AM to 3:00 PM Nepal time.
- Stocks have a daily price movement limit of 10%.
- Settlement takes two working days. The script also warns me if a trade is close to a Nepali holiday.

## How to run it

You'll need:

- Python 3.10 or above
- A Telegram bot
- API keys for DeepSeek, Gemini and Groq

Clone the repo and install the requirements:

```bash
git clone https://github.com/aviy-bit/nepse-agent.git
cd nepse-agent
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, use `.venv\Scripts\activate` to activate the virtual environment.

Create a `.env` file inside the project folder and add your keys:

```env
TELEGRAM_BOT_TOKEN=your_bot_token
TELEGRAM_CHAT_ID=your_chat_id
DEEPSEEK_API_KEY=your_deepseek_key
GEMINI_API_KEY=your_gemini_key
GROQ_API_KEY=your_groq_key
```

All five values are required. If any of them is missing, the script will stop and tell you which one.

Make sure you don't upload your `.env` file to GitHub.

Now run:

```bash
python main.py
```

You'll see a few JSON files and a log file appear in the folder. The script uses these to save price history, trades and positions so it can pick up where it left off after a restart.

## Running it on a server

I use Railway to keep mine running without having to leave my laptop on.

Add the five environment variables in Railway and deploy the project. There's a small web server in the script for the deployment.

I also recommend keeping the dependencies in `requirements.txt` as normal pip packages. Git-based dependencies gave me trouble during deployment.

## Things that still need work

- **Price history:** The script collects its own data, so it needs a few weeks before indicators like RSI and MACD become useful.
- **Live data:** I'm using unofficial sources for NEPSE data. If one of those websites changes its layout or goes down, parts of the script might break.
- **Fallback data:** If all the live sources fail, it uses sample data and sends a warning. I don't use those signals to make trades.
- **Market context:** Some of the economic and political information in the AI prompts is added manually, so I have to update it from time to time.
- **Backtesting:** I haven't tested the signals against historical trades yet. Two or three AI models agreeing doesn't necessarily mean the trade is good.

## Contributing

If you find a bug or have an idea that could make this better, feel free to open an issue or a pull request. I'm learning as I build this, so suggestions are welcome.

## License

MIT. Feel free to use it, modify it or build on top of it.
