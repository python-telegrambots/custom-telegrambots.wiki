## Explanation 

This is almost the quickest way you can setup an handler and listen for updates.

## Code

``` py
from telegrambots.custom import TelegramBot, MessageContext, filters as flts


bot = TelegramBot("BOT_TOKEN")
dp = bot.dispatcher


@dp.add.handlers.via_decorator.message(
    flts.messages.regex("^/start") & flts.messages.private
)
async def starting(context: MessageContext):
    await context.reply_text("Started")


if __name__ == "__main__":
    dp.unlimited("message")

```