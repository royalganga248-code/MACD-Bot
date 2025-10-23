# Telegram MACD-Bot

## Описание  
Бот с анализом MACD на парах USDT-SWAP (API OKX) с кнопками выбора временных рамок.

## Установка и деплой  
1. Создайте репозиторий.  
2. Создайте файлы как выше.  
3. Установите переменные окружения: `BOT_TOKEN`, `WEBHOOK_URL`.  
   - `WEBHOOK_URL` должен быть публичным URL вашего сервиса (например `https://yourapp.onrender.com/`).  
4. Разверните на Render (Free Web Service). Укажите команду запуска: `uvicorn main:app --host 0.0.0.0 --port ${PORT}`.  
5. После запуска бота Telegram будет направлять обновления на ваш URL.

## Важно  
- На Render Free план бесплатен, но сервис «Web Service» должен отвечать HTTP-запросам. Polling не подходит. :contentReference[oaicite:3]{index=3}  
- Убедитесь, что бот получает обновления через webhook: вызов `/setWebhook` сделан. :contentReference[oaicite:4]{index=4}  
