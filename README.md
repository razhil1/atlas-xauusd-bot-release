# Atlas XAUUSD Bot — Windows download

A Windows desktop auto-trading bot focused on **XAU/USD (gold)** for
MetaTrader 5, with prop-firm risk guardrails: equity-based daily-loss
and drawdown locks, profit-target lock, session/spread/news filters,
and risk-based lot sizing. It also bundles the `AtlasXAUUSD.mq5`
Expert Advisor and presets if you prefer running the strategy inside
MT5.

This repository contains **releases only** — no source code. The exe is
free to use as-is (see the LICENSE inside the download).

## Download

Go to **[Releases](../../releases/latest)** and download the latest
`AtlasXAUUSDBot-vX.Y.Z.zip` plus its `.sha256` checksum file.

Verify the checksum before running (PowerShell):

```powershell
Get-FileHash .\AtlasXAUUSDBot-v1.0.0.zip -Algorithm SHA256
```

Compare it with the value in the `.sha256` file. Only run the exe if
they match. Windows SmartScreen may warn about an unsigned exe from a
small publisher; after verifying the checksum, choose
"More info → Run anyway".

## System requirements

- Windows 10/11 PC or VPS that stays on while trading.
- MetaTrader 5 terminal installed and logged in to your account, with
  XAUUSD (gold) in Market Watch.
- No Python installation needed; everything is in the exe.

## Install and configure

1. Unzip the download and run `AtlasXAUUSDBot.exe`.
2. **Configuration** tab:
   - MT5 terminal path: blank for auto, or point to `terminal64.exe`.
   - Login `0` attaches to your already-running logged-in terminal
     (recommended). Or enter login + server; the password is entered
     on the Dashboard, kept in memory for the session only, and never
     saved.
   - Symbol override: blank auto-detects gold (`XAUUSD`, `GOLD`,
     broker suffix variants).
   - Prop preset: 2-Step, 1-Step, Instant/Trailing, FundedNext-style,
     FTMO-style, or Custom — then **edit the rules to match your
     firm's current rules**: account size, target %, daily loss %,
     max drawdown % (static/trailing), minimum trading days.
   - Risk defaults are conservative: 0.5% per trade, personal daily
     stop 2%, max 3 trades/day. Save the configuration.
3. **Dashboard** tab: **Connect to MT5**. The bot starts in monitor
   mode — it watches, logs signals, and sends no orders.
4. Test on a **demo account** through several London/New York
   sessions before even considering a challenge or funded account.
5. To arm trading, click **Enable trading…** and read the warnings.
   Trading is enabled for that session only and turns off when the
   app closes. MT5 Algo Trading must be enabled in the terminal.

Configuration is stored in `%APPDATA%\AtlasXAUUSDBot\config.json`
(export/import supported; no password is stored). Logs and the trade
journal are in the same folder.

## How it trades

H1 EMA 50/200 + ADX trend filter, M15 pullback entries on closed
candles (RSI recovery + EMA reclaim, or engulfing), long and short,
one position at a time, ATR stop-loss, 2R take-profit, breakeven at
1R, ATR trailing stop. London/New York session filter, spread cap,
news blackout windows, Friday cutoff, weekend close, cooldown, and a
daily trade cap. No martingale, no grid.

Lot sizing is risk-based and always rounds down: on a $10,000 account
at 0.5% risk ($50), a $5 gold stop sizes to 0.10 lot and a $10 stop
to 0.05 lot. If the minimum lot would over-risk, the trade is blocked.

The **EA Installer** tab can copy the bundled EA and presets into your
MT5 data folder if you prefer the in-terminal version. Run either the
desktop bot **or** the EA on an account, never both with the same
magic number.

## Safety warnings — read these

- **Trading is disabled by default.** Demo first, always.
- Use only on accounts/prop firms where automated trading / EAs are
  **explicitly allowed**. Many firms require an EA add-on. This bot is
  transparent and does not disguise automated activity; trying to hide
  bot use can void your account.
- Prop presets are starting points. **Verify your firm's current
  rules** for your exact account before arming.
- **No profit is guaranteed.** Automated trading can lose money,
  including challenge fees. You are responsible for your
  configuration and every order placed on your account.
- Keep the PC/VPS, MT5 terminal, and this app running while armed;
  a closed terminal cannot manage stops or guardian locks.
