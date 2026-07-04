### Generate a Token for a Brand New Bot
- Open the verified `@BotFather` chat and send `/newbot`
- Type a friendly `display name` for your bot when prompted
- Enter a `unique username` for your bot. (e.g., asim_alerts_bot)
- Capture the `Token`


> Treat this new token exactly like a database password or a private SSH key


### Revoke and Get a New Token for an Existing Bot
- Search for `@BotFather` in your Telegram app
- Send the command `/mybots` in the chat
- Click on the `username` of the bot that needs the new authorized token
- Click on the `API Token` button from the options menu that appears
- Click `Revoke current token`


## test auth token
```bash
export T_TOKEN=1234567890:XYZABCx9xx8xxx7xxx-XXXxxxXx123xxx

curl -s https://api.telegram.org/bot${T_TOKEN}/getMe | jq
# {
#   "ok": true,
#   "result": {
#     "id": 1234567890,
#     "is_bot": true,
#     "first_name": "change your bot's name.",
#     "username": "asim_test_bot",
#     "can_join_groups": true,
#     "can_read_all_group_messages": false,
#     "supports_inline_queries": false,
#     "supports_guest_queries": false,
#     "can_connect_to_business": false,
#     "has_main_web_app": false,
#     "has_topics_enabled": false,
#     "allows_users_to_create_topics": false,
#     "can_manage_bots": false,
#     "supports_join_request_queries": false
#   }
# }
```
