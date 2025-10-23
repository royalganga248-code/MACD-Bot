import os
import logging
import requests
import pandas as pd
import asyncio
import aiohttp
import re
import time

from fastapi import FastAPI, Request, Response
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes

TOKEN = os.getenv("BOT_TOKEN")
if not TOKEN:
    raise ValueError("BOT_TOKEN не найден в переменных окружения.")

BASE_URL = "https://www.okx.com"
LIMIT_SYMBOLS = 100
SEMAPHORE_LIMIT = 3
TOLERANCE = 0.00001

logging.basicConfig(
    level=logging.WARNING,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

def clean_telegram_text(text):
    return re.sub(r'[\ud800-\udfff]', '', text)

def get_top_symbols():
    url = f"{BASE_URL}/api/v5/market/tickers?instType=SWAP"
    try:
        response = requests.get(url)
        data = response.json()
        tickers = data.get("data", [])
        top = sorted(
            [t for t in tickers if t['instId'].endswith("USDT-SWAP")],
            key=lambda x: float(x.get('volCcy24h') or 0),
            reverse=True
        )
        return [t['instId'] for t in top[:LIMIT_SYMBOLS]]
    except Exception as e:
        logging.warning(f"Ошибка при получении топ-символов: {str(e)[:50]}")
        return []

async def get_klines(session, symbol, tf):
    url = f"{BASE_URL}/api/v5/market/candles?instId={symbol}&bar={tf}&limit=50"
    await asyncio.sleep(0.1)
    try:
        async with session.get(url) as response:
            if response.status == 429:
                logging.warning(f"{symbol}: HTTP статус 429")
                return None
            if response.status != 200:
                logging.warning(f"{symbol}: HTTP статус {response.status}")
                return None
            d = await response.json()
            if 'data' not in d or not d['data']:
                return None
            raw = d['data']
            col_count = len(raw[0])
            columns = {
                9: ['ts', 'open', 'high', 'low', 'close', 'vol', 'volCcy', 'volCcyQuote', 'confirm'],
                13: ['ts', 'open', 'high', 'low', 'close', 'vol', 'volCcy', 'volCcyQuote',
                     'confirm', 'chg24h', 'chg24hPct', 'sodUtc0', 'sodUtc8']
            }
            if col_count not in columns:
                logging.warning(f"{symbol}: неизвестный формат свечей ({col_count} колонок)")
                return None
            df = pd.DataFrame(raw, columns=columns[col_count])
            df = df.iloc[::-1]
            df['close'] = df['close'].astype(float)
            return df
    except Exception as e:
        logging.warning(f"{symbol}: ошибка загрузки свечей ({str(e)[:50]})")
        return None

def get_macd_signal(df):
    if len(df) < 26:
        raise ValueError("Недостаточно данных для расчёта MACD")
    ema12 = df['close'].ewm(span=12).mean()
    ema26 = df['close'].ewm(span=26).mean()
    macd_line = ema12 - ema26
    signal_line = macd_line.ewm(span=9).mean()
    return macd_line.iloc[-2], signal_line.iloc[-2]

async def check_signals(tf1, tf2):
    symbols = get_top_symbols()
    results = []
    bad_symbols = []

    semaphore = asyncio.Semaphore(SEMAPHORE_LIMIT)
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_and_check_symbol(session, semaphore, s, tf1, tf2, bad_symbols) for s in symbols]
        checked = await asyncio.gather(*tasks)

    signals = [s for s in checked if s]
    return signals, len(symbols), bad_symbols

async def fetch_and_check_symbol(session, semaphore, symbol, tf1, tf2, bad_symbols):
    async with semaphore:
        try:
            df1 = await get_klines(session, symbol, tf1)
            df2 = await get_klines(session, symbol, tf2)
            if df1 is None or df2 is None:
                logging.warning(f"{symbol}: нет данных по свечам (df1={df1 is not None}, df2={df2 is not None})")
                bad_symbols.append(symbol)
                return None

            macd1, signal1 = get_macd_signal(df1)
            macd2, signal2 = get_macd_signal(df2)

            base = symbol.split('-')[0]
            if (macd1 - signal1) > TOLERANCE and (macd2 - signal2) < -TOLERANCE:
                return f"{base}🟢"
            elif (macd1 - signal1) < -TOLERANCE and (macd2 - signal2) > TOLERANCE:
                return f"{base}🔴"
        except Exception as e:
            logging.warning(f"{symbol}: ошибка анализа ({str(e)[:50]})")
            bad_symbols.append(symbol)
            return None

async def start_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    keyboard = [
        [InlineKeyboardButton("📉 MACD 5m ➜ 1m", callback_data='5m_1m')],
        [InlineKeyboardButton("📈 MACD 30m ➜ 5m", callback_data='30m_5m')]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text('Выберите анализ MACD:', reply_markup=reply_markup)

async def button_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    tf1, tf2 = query.data.split("_")
    summary_title = f"📊 MACD сводка: {tf1} ➜ {tf2}"
    await query.edit_message_text("🕐 Анализируем сигналы...")

    start_time = time.time()
    signals, total_checked, bad = await check_signals(tf1, tf2)
    duration = time.time() - start_time

    result_text = summary_title + "\n"
    result_text += ''.join(signals) + "\n" if signals else '⚠️ Нет сигналов.\n'
    result_text += f"\n📦 Обработано пар: {total_checked}"
    result_text += f"\n⏱️ Время анализа: {duration:.2f} сек."

    if bad:
        bad_preview = ', '.join(bad[:10])
        result_text += f"\n⚠️ Нет данных по {len(bad)} парам: {bad_preview}{'...' if len(bad) > 10 else ''}"

    result_text = clean_telegram_text(result_text)

    MAX_LENGTH = 4000
    chunks = [result_text[i:i+MAX_LENGTH] for i in range(0, len(result_text), MAX_LENGTH)]
    for chunk in chunks:
        await query.message.reply_text(chunk)
        await asyncio.sleep(0.5)

app = FastAPI()
application = (
    Application.builder()
    .token(TOKEN)
    .build()
)

application.add_handler(CommandHandler("start", start_cmd))
application.add_handler(CallbackQueryHandler(button_handler))

@app.on_event("startup")
async def on_startup():
    webhook_url = os.getenv("WEBHOOK_URL")
    if not webhook_url:
        raise ValueError("WEBHOOK_URL не найден в переменных окружения.")
    await application.bot.set_webhook(webhook_url)
    await application.initialize()
    await application.start()

@app.post("/")
async def handle_update(request: Request) -> Response:
    data = await request.json()
    update = Update.de_json(data, application.bot)
    await application.process_update(update)
    return Response(status_code=200)

@app.on_event("shutdown")
async def on_shutdown():
    await application.stop()
    await application.shutdown()

if __name__ == "__main__":
    import uvicorn
    uvicorn.run("main:app", host="0.0.0.0", port=int(os.getenv("PORT", "8000")), log_level="info")
