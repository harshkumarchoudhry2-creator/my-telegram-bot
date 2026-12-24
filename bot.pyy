import os
import re
import threading
from flask import Flask
from telegram.ext import Application, CommandHandler, MessageHandler, filters

# --- FLASK SERVER (Keeps the bot awake on Render) ---
flask_app = Flask(__name__)

@flask_app.route('/')
def home():
    return "Bot is alive and running!"

def run_flask():
    flask_app.run(host='0.0.0.0', port=8080)

# --- 1. THE MATH CHECKER ---
def luhn_check(clean_number):
    if not clean_number.isdigit() or not (13 <= len(clean_number) <= 19):
        return False
    digits = [int(d) for d in clean_number]
    checksum = 0
    for i, d in enumerate(reversed(digits)):
        if i % 2 == 1:
            d *= 2
            if d > 9: d -= 9
        checksum += d
    return checksum % 10 == 0

# --- 2. THE BRAND DETECTOR ---
def get_card_brand(clean_number):
    if clean_number.startswith('4'): return '💳 Visa'
    elif clean_number[:2] in ['51','52','53','54','55']: return '💳 Mastercard'
    elif clean_number[:2] in ['34', '37']: return '💳 American Express'
    elif clean_number[:4] == '6011' or clean_number[:2] == '65': return '💳 Discover'
    else: return '🏦 Unknown Brand'

# --- 3. THE COMMANDS ---
async def start(update, context):
    await update.message.reply_text(
        "👋 <b>Welcome to the Pro CC Checker!</b>\n\n"
        "Send me a credit card number and I will tell you:\n"
        "✅ If the math format is valid\n"
        "💳 What brand the card is\n\n"
        "<i>Disclaimer: Math check only. Not real/active.</i>",
        parse_mode='HTML'
    )

# --- 4. THE MESSAGE HANDLER ---
async def handle_message(update, context):
    user_text = update.message.text
    match = re.search(r'[\d\s\-]{13,25}', user_text)
    
    if match:
        card_number = match.group(0)
        clean_number = card_number.replace(" ", "").replace("-", "")
        
        if luhn_check(clean_number):
            brand = get_card_brand(clean_number)
            formatted_number = " ".join([clean_number[i:i+4] for i in range(0, len(clean_number), 4)])
            
            message = (
                f"✅ <b>VALID FORMAT</b>\n\n"
                f"<b>Card:</b> <code>{formatted_number}</code>\n"
                f"<b>Brand:</b> {brand}\n"
                f"<b>Status:</b> Mathematically Valid"
            )
            await update.message.reply_text(message, parse_mode='HTML')
        else:
            await update.message.reply_text(f"❌ <b>INVALID FORMAT</b>\n\nThe number <code>{card_number}</code> fails the math check.", parse_mode='HTML')
    else:
        await update.message.reply_text("I didn't see a card number. Try sending a 13 to 19 digit number!")

# --- 5. STARTING THE BOT ---
TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN")

if __name__ == '__main__':
    # Start the Flask server in the background
    threading.Thread(target=run_flask).start()
    
    if TOKEN:
        app = Application.builder().token(TOKEN).build()
        app.add_handler(CommandHandler("start", start))
        app.add_handler(MessageHandler(filters.TEXT, handle_message))
        print("🚀 Cloud Bot is running...")
        app.run_polling()
    else:
        print("ERROR: TELEGRAM_BOT_TOKEN not found!")
