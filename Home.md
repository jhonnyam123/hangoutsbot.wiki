This project is a fork of https://github.com/hangoutsbot/hangoutsbot for basic instructions see:
https://github.com/hangoutsbot/hangoutsbot/blob/master/README.md and the original wiki.

This project has some improvemets on the telesync plugin for example syncing replys including the beginning of the message replied to.

# Setup
## Sync replies from TG
* In the telesync blog from config.json you need to set `"sync_reply_to":true`.
* Synced messages (HO -> Telegram) are always from the bot, so if you want the actual name in the original message replied to, you need to set `"bot_name":<pre name>`

## Use g+ Profilename in Hangouts
Users can bind there g+ profile name to the Telegram profile so the bot can use the g+ profilename on the HO side instead of the Telegram prename.

Users have to use the comand /syncprofile in a private Telegram chat with the sync bot and then post the reply in to a private HO with the HO bot.

To unbind the profiles use /unsyncprofile in a privat chat with the Tlegram bot.