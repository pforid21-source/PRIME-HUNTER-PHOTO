PRIME HUNTER PHOTO — Render deployment

Repository files:
- server.js
- package.json
- public/index.html

Render settings:
- New Web Service -> connect this GitHub repository
- Runtime: Node
- Build Command: npm install
- Start Command: npm start

Environment Variables (Render -> Environment):
- TELEGRAM_BOT_TOKEN = your NEW bot token
- TELEGRAM_CHAT_ID = destination Telegram chat ID

Important:
Revoke the bot token previously pasted into chat using @BotFather /revoke.
Never put the bot token in public files or send it in chat.
The bot must be started by the recipient / added to the destination group.
Secure the public upload endpoint with authentication/rate limits before production use.
