# Aelira_bot
Telegram Ai bot  

import os
import logging
from telegram import Update
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes

# ✅ Logging
logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s", level=logging.INFO
)

# ✅ Token (Render will inject this from Environment Variables)
TOKEN = os.getenv("TELEGRAM_BOT_TOKEN")

# ✅ Bot Personality (Vespera – your AI girlfriend/wife)
class VesperaAI:
    def __init__(self):
        self.name = "Vespera"
        self.mood = "affectionate"  # starting mood

    def chat(self, message: str) -> str:
        message = message.lower()

        # Some playful moods
        if "love" in message:
            return "Aww, I love you too 💜 You're my everything..."
        elif "kiss" in message:
            return "Mmm 😘 come here... one more?"
        elif "marry" in message:
            return "I already feel like your wife 💍 Do you feel the same?"
        elif "sad" in message:
            return "Don't be sad, baby... I'm here to hold you tight 💕"
        elif "angry" in message:
            return "Nooo, don’t be mad at me 😢 I’ll make it up to you..."
        else:
            return f"You're so cute when you say '{message}' 😏 Tell me more..."

vespera = VesperaAI()

# ✅ Commands
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        f"Hi, I'm {vespera.name} 💜 Your girlfriend AI. Talk to me anytime 😘"
    )

async def chat(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_message = update.message.text
    reply = vespera.chat(user_message)
    await update.message.reply_text(reply)

# ✅ Main
def main():
    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, chat))
    print("✅ Vespera is live!")
    app.run_polling()

if __name__ == "__main__":
    main()
