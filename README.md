 from telethon import TelegramClient, events, sync
from telethon.tl.functions.stickers import CreateStickerSetRequest
from telethon.tl.types import InputStickerSetShortName, InputMediaUploadedDocument, InputDocument, InputStickerSetItem

# Настройки
api_id = 'YOUR_API_ID'
api_hash = 'YOUR_API_HASH'
bot_token = 'YOUR_BOT_TOKEN'

# Подключение к Telegram
client = TelegramClient('session_name', api_id, api_hash).start(bot_token=bot_token)

# Функция для создания набора стикеров
async def create_sticker_set(title, short_name, stickers):
    input_sticker_set_item = []
    for sticker in stickers:
        input_sticker_set_item.append(
            InputStickerSetItem(
                document=InputDocument(id=sticker['file_id'], access_hash=sticker['access_hash'], file_reference=b''),
                emoji=sticker['emoji']
            )
        )
    
    await client(CreateStickerSetRequest(
        user_id='me',
        title=title,
        short_name=short_name,
        stickers=input_sticker_set_item,
        masks=False
    ))

# Пример использования
stickers = [
    {'file_id': 'YOUR_FILE_ID_1', 'access_hash': 'YOUR_ACCESS_HASH_1', 'emoji': '😊'},
    {'file_id': 'YOUR_FILE_ID_2', 'access_hash': 'YOUR_ACCESS_HASH_2', 'emoji': '😄'}
]

with client:
    client.loop.run_until_complete(create_sticker_set('My Sticker Pack', 'my_sticker_pack', stickers))
