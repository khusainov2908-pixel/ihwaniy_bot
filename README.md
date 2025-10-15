# ihwaniy_bot
import telebot
from telebot import types

# === BOT TOKEN VA ADMIN ID ===
BOT_TOKEN = "8361805850:AAFG8NxWpBHY7xfAg-WqkG82ucnsCJrO8B8"
ADMIN_ID = 8088054855

bot = telebot.TeleBot(BOT_TOKEN)

# === Boshlanish ===
@bot.message_handler(commands=['start'])
def start(message):
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("🇺🇿 O'zbek tili", "🇷🇺 Русский язык")
    bot.send_sticker(message.chat.id, "CAACAgIAAxkBAAEI5m9mX_4S3sM8P-8Zz1YjlSuGduo4bwACdBgAAq8RyUoJxYB70I_fGy8E")
    bot.send_message(message.chat.id,
                     "Assalomu alaykum, 😊\nIHWANIY do‘konining rasmiy botiga xush kelibsiz!\n\nTilni tanlang 👇",
                     reply_markup=markup)

@bot.message_handler(func=lambda m: m.text in ["🇺🇿 O'zbek tili", "🇷🇺 Русский язык"])
def choose_lang(message):
    if "O'zbek" in message.text:
        bot.send_message(message.chat.id, "Ismingizni yozing, iltimos 😊")
        bot.register_next_step_handler(message, ask_name_uz)
    else:
        bot.send_message(message.chat.id, "Пожалуйста, напишите ваше имя 😊")
        bot.register_next_step_handler(message, ask_name_ru)

# === O'zbekcha buyurtma ===
def ask_name_uz(message):
    name = message.text
    bot.send_message(message.chat.id, f"Rahmat, {name}! 😊\nTelefon raqamingizni yozing:")
    bot.register_next_step_handler(message, ask_phone_uz)

def ask_phone_uz(message):
    phone = message.text
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("👕 Lux", "✨ Premium")
    bot.send_message(message.chat.id, "Qanday futbolka turini tanlaysiz?", reply_markup=markup)
    bot.register_next_step_handler(message, ask_tshirt_uz)

def ask_tshirt_uz(message):
    tshirt = message.text
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("⚪ Oq", "⚫ Qora")
    bot.send_message(message.chat.id, "Futbolka rangini tanlang 🎨", reply_markup=markup)
    bot.register_next_step_handler(message, ask_cap_uz, tshirt)

def ask_cap_uz(message, tshirt):
    color = message.text
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("🧢 Kepka kerak", "🚫 Kepka kerak emas")
    bot.send_message(message.chat.id, "Kepka xohlaysizmi? 👇", reply_markup=markup)
    bot.register_next_step_handler(message, ask_photo_uz, tshirt, color)

def ask_photo_uz(message, tshirt, color):
    cap = message.text
    msg = ("📸 Iltimos, o‘zingizga kerakli futbolka yoki tovarning rasmini yuboring!\n\n"
           "Agar rasm yubormasangiz, buyurtmani davom ettira olmaymiz 🙏")
    bot.send_message(message.chat.id, msg)
    bot.register_next_step_handler(message, after_photo_uz, tshirt, color, cap)

def after_photo_uz(message, tshirt, color, cap):
    if not message.photo:
        bot.send_message(message.chat.id, "😅 Rasm yuborilmadi, iltimos qayta yuboring!")
        bot.register_next_step_handler(message, after_photo_uz, tshirt, color, cap)
        return

    bot.send_sticker(message.chat.id, "CAACAgIAAxkBAAEI5nVmX_9btlS5tABmxd53XsvF4ULkPgACbBgAAq8RyUqh_z5ZyoC7PS8E")
    bot.send_message(message.chat.id,
                     "📸 Rasm olindi. 5–15 daqiqa ichida sizning zakazingizning narxi e’lon qilinadi.\n"
                     "Iltimos, shu vaqt oralig‘ida online bo‘ling 🤍")
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("📱 Chexol qo‘shmoqchiman", "❌ Chexol kerak emas")
    bot.send_message(message.chat.id, "Siz iPhone uchun chexol ham xarid qilmoqchimisiz? 📱", reply_markup=markup)
    bot.register_next_step_handler(message, ask_case_uz)

def ask_case_uz(message):
    if "Chexol kerak emas" in message.text:
        bot.send_message(message.chat.id,
                         "😊 Rahmat! Zakazingiz 5–15 daqiqa ichida baholanadi.\n"
                         "Iltimos, shu vaqt ichida online bo‘ling 🤍")
        return
    models = [f"iPhone {i}" for i in range(6, 18)]
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    for i in range(0, len(models), 2):
        markup.add(models[i], models[i + 1] if i + 1 < len(models) else "")
    bot.send_message(message.chat.id, "Qaysi iPhone modeliga chexol kerak? 📱", reply_markup=markup)
    bot.register_next_step_handler(message, ask_payment_uz)

def ask_payment_uz(message):
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    markup.add("💳 UzCard", "💳 Visa")
    bot.send_message(message.chat.id, "To‘lov turini tanlang 💰", reply_markup=markup)
    bot.register_next_step_handler(message, payment_info_uz)

def payment_info_uz(message):
    if "UzCard" in message.text:
        bot.send_message(message.chat.id, 
            "💰 Iltimos, buyurtma uchun toʻlov qilib bering!\n"
            "📜 Buyurtmangiz boshlanishi uchun CHEK tashlab bering!\n\n"
            "💳 Abdujalil Xusainov\n"
            "5614 6835 8877 9538")
    else:
        bot.send_message(message.chat.id, 
            "💰 Iltimos, buyurtma uchun toʻlov qilib bering!\n"
            "📜 Buyurtmangiz boshlanishi uchun CHEK tashlab bering!\n\n"
            "💳 Shovkat Amanov\n"
            "4278 3200 2481 9970")
    bot.register_next_step_handler(message, payment_done_uz)

def payment_done_uz(message):
    if message.photo:
        bot.send_sticker(message.chat.id, "CAACAgIAAxkBAAEI5nhmX_97bFY8bglbGm98w96DJ1EohgACQxgAAq8RyUq5fSeW6mhhMy8E")
        bot.send_message(message.chat.id,
                         "✅ Zakazingiz qabul qilindi!\n"
                         "5–15 daqiqa ichida narx e’lon qilinadi.\n"
                         "Iltimos, shu vaqt oralig‘ida online bo‘ling 🤍")
        bot.send_message(ADMIN_ID, "📩 Mijoz to‘lov chekini yubordi!")
    else:
        bot.send_message(message.chat.id, "😅 Iltimos, to‘lov chekini yuboring.")

# === Botni ishga tushirish ===
print("🤖 Bot ishga tushdi...")
bot.polling(none_stop=True)
