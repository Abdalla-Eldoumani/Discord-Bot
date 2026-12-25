# Zon't counter

A Discord bot I made in May 2025 for the Nicki Minaj "zon't zo it" meme. It reads the chat, and when somebody says it, the bot answers with how many times it's been said.

```
someone: zon't zo it
bot: Zon't Counter: 1
```

It isn't picky. Any message with "zo" in it counts, so "zoom" and "amazon" do too. The count goes back to zero when the bot restarts.

## Running it

You need Python 3.8 or newer.

1. Make an application in [Discord's developer portal](https://discord.com/developers/applications). On its Bot page, turn on the Message Content intent and copy the token.
2. Invite the bot to your server with permission to view channels and send messages.
3. Put the token in a file called `.env`, as `TOKEN=your-token`.
4. Run `pip install -r requirements.txt` and then `python discord_bot.py`.

`discloud.config` is for hosting it on Discloud.

The code is under the [MIT License](LICENSE.md).
