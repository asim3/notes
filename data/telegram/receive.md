## read all incoming messages via `getUpdates`

## Important limit to know first
- Telegram only keeps updates for **24 hours**
- `getUpdates` only returns messages that haven't been acknowledged yet (i.e., not already fetched with a higher `offset`)
- So "all incoming messages" really means "all *unacknowledged* messages from the last 24h"
- there's no full historical log via the Bot API


## get all chats
By default this returns up to 100 updates
```bash
curl -s "https://api.telegram.org/bot${T_TOKEN}/getUpdates" | jq
# {
#   "ok": true,
#   "result": [ ... ]
# }

curl -s "https://api.telegram.org/bot${T_TOKEN}/getUpdates?limit=1" | jq
# {
#   "ok": true,
#   "result": [
#     {
#       "update_id": 123456789,
#       "message": {
#         "message_id": 6,
#         "from": {
#           "id": 9988776655,
#           "is_bot": false,
#           "first_name": "Asim",
#           "last_name": "12345",
#           "username": "asim12345",
#           "language_code": "ar"
#         },
#         "chat": {
#           "id": 9988776655,
#           "first_name": "Asim",
#           "last_name": "12345",
#           "username": "asim12345",
#           "type": "private"
#         },
#         "date": 1234567890,
#         "text": "From my phone"
#       }
#     }
#   ]
# }
```


## acknowledged (Old messages were read)
This keeps calling `getUpdates` with an increasing `offset` until nothing's left — draining the full backlog, not just the first 100.
```bash
curl -s "https://api.telegram.org/bot${T_TOKEN}/getUpdates?limit=1&offset=123456790" | jq
curl -s "https://api.telegram.org/bot${T_TOKEN}/getUpdates?limit=1&offset=123456791" | jq
curl -s "https://api.telegram.org/bot${T_TOKEN}/getUpdates?limit=1&offset=123456792" | jq
curl -s "https://api.telegram.org/bot${T_TOKEN}/getUpdates?limit=1&offset=123456793" | jq
# {
#   "ok": true,
#   "result": []
# }
```


## pull updates
`getUpdates` pulls updates from **every chat the bot is part of**, not just one specific user or group.

That includes:
- Direct messages from any user who has messaged the bot
- Messages from any group/supergroup the bot is a member of (subject to privacy mode rules covered earlier)
- Channel posts, if the bot is added to a channel
- Callback queries (button clicks), edited messages, etc. — all mixed into the same `result` array

## How to tell them apart
Each update's `message.chat` object tells you the source:

`.message.chat.type` will be one of:
- `private` — DM with a single user
- `group` / `supergroup` — group chat
- `channel` — channel post

> Calling `getUpdates` while a webhook is active returns an error — you have to `deleteWebhook` first.
