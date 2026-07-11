# 🤖 Trading Bot - Complete User Guide

## Quick Start (5 Minutes)

### 1. Install
```bash
cd trading-bot
pip install -r requirements.txt
```

### 2. Get API Keys
- **Binance**: https://www.binance.com/en/account/manage-my-api-key
- Create key → Enable trading → Copy Key & Secret

### 3. Setup Environment
```bash
cp .env.example .env
# Edit .env and paste your API keys
```

### 4. Test Paper Trading
```bash
# Edit config.yaml - set testnet: true
python src/bot.py
# Watch it run for 1-2 hours before going live
```

### 5. Go Live
```bash
# Edit config.yaml - set testnet: false
python src/bot.py
```

---

## Configuration Quick Reference

Edit `config.yaml`:

```yaml
exchange:
  name: "binance"
  testnet: true  # ⭐ START WITH TRUE!

pairs:
  crypto: ["BTC/USDT", "ETH/USDT"]
  forex: ["EUR/USD", "GBP/USD"]

risk_management:
  max_position_size: 1.0        # % per trade
  stop_loss_percent: 2.0        # % stop loss
  take_profit_percent: 5.0      # % take profit
  max_daily_loss: 3.0           # Max loss per day %
  max_concurrent_trades: 2      # Max open trades
```

---

## How It Works

**Every 60 seconds the bot:**

1. Fetches current prices
2. Analyzes using 4 indicators (RSI, MACD, Bollinger Bands, EMA)
3. Generates buy/sell signals (needs 70%+ confidence)
4. Opens trades automatically
5. Monitors for exits (stop-loss or take-profit)
6. Sends Telegram alerts

**Example Output:**
```
[INFO] BTC/USDT (1h): BUY Confidence: 85%
[INFO] Trade opened: BUY 0.005 BTC at $42,500
[INFO] Trade closed: ETH/USDT - P&L: +$12.50 (2.5%)
```

---

## The Strategy (4 Indicators)

| Indicator | Buy Signal | Sell Signal |
|-----------|-----------|------------|
| **RSI** | RSI < 30 (oversold) | RSI > 70 (overbought) |
| **MACD** | MACD crosses above signal | MACD crosses below signal |
| **Bollinger Bands** | Price at lower band | Price at upper band |
| **EMA** | Fast EMA > Slow EMA | Fast EMA < Slow EMA |

**Confidence Score:** 3+ indicators agree = Trade executed ✅

---

## Risk Management (Automatic)

✅ Position sizing (1-2% per trade)
✅ Stop-loss (2% loss auto-exit)
✅ Take-profit (5% profit auto-exit)
✅ Daily loss limit (stops trading at 3% loss)
✅ Max concurrent trades (2 trades max)

---

## Telegram Setup (Optional)

1. Message **@BotFather** on Telegram
2. Type `/newbot` → Create your bot → Get **Token**
3. Message your new bot anything
4. Visit: `https://api.telegram.org/bot{TOKEN}/getUpdates`
5. Find your **chat_id**
6. Add both to `.env`:
```
TELEGRAM_BOT_TOKEN=your_token
TELEGRAM_CHAT_ID=your_chat_id
```

**Get alerts:**
- 🟢 Buy signals
- 🔴 Sell signals
- 📊 Trade opened/closed
- ⚠️ Errors

---

## File Structure

```
trading-bot/
├── src/
│   ├── bot.py           # Main bot
│   ├── strategy.py      # 4 indicators
│   ├── risk_manager.py  # Risk control
│   ├── exchange.py      # API connector
│   ├── notifications.py # Telegram alerts
│   └── logger.py        # Logging
├── config.yaml          # Settings
├── .env                 # API keys
└── requirements.txt     # Dependencies
```

---

## Common Commands

```bash
# Start bot
python src/bot.py

# View logs real-time
tail -f trading_bot.log

# Check logs
cat trading_bot.log

# Stop bot
Ctrl + C
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Bot won't start | Check Python installed: `python --version` |
| No API connection | Verify API key/secret in `.env` |
| No trading signals | Lower `confidence_threshold` to 0.6 or increase `take_profit_percent` |
| Too many trades | Increase `confidence_threshold` to 0.8 |
| Losing money | Decrease `max_position_size` to 0.5 |

---

## ⚠️ Important Safety Rules

1. **ALWAYS test with `testnet: true` first** (24-48 hours minimum)
2. **Start with small position sizes** (0.5-1%)
3. **Monitor daily** - Don't leave unattended
4. **Keep API keys safe** - Never share `.env` file
5. **Understand the strategy** before using real money
6. **Use stop-loss always** - Never trade without it

---

## Example Workflow

```
Day 1:
- Set testnet: true
- Run bot for 24 hours
- Review logs and trades
- Adjust settings if needed

Day 2:
- If happy with results
- Set testnet: false
- Start with 1% position size
- Monitor closely

Day 3+:
- Watch for 1 week
- Increase position size gradually
- Adjust stop-loss/take-profit based on results
```

---

## Quick Settings Adjustments

**Too many false signals?**
```yaml
confidence_threshold: 0.8  # Increase from 0.7
```

**Not enough trades?**
```yaml
max_position_size: 2.0  # Increase from 1.0
take_profit_percent: 3.0  # Decrease from 5.0
```

**Too risky?**
```yaml
max_position_size: 0.5  # Decrease
stop_loss_percent: 1.5  # Tighter stops
max_daily_loss: 1.0  # Lower limit
```

---

## What Gets Logged

Check `trading_bot.log` for:
- All trades opened/closed
- Profit/loss per trade
- Buy/sell signals detected
- Any errors or issues
- Indicator values

---

## Support

- Check logs: `cat trading_bot.log`
- Review config: Ensure valid YAML
- Test API: Verify keys work in Binance
- Start paper trading: Always test first

---

**Ready? Start with Step 1: Install → Test Paper Trading → Go Live! 🚀**
