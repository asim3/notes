[web](https://web.telegram.org/)
[docs](https://core.telegram.org/bots/features)
[methods](https://core.telegram.org/bots/api#available-methods)


## send text (GET)
```bash
curl "https://api.telegram.org/bot${T_TOKEN}/sendMessage" \
  -d chat_id="1234567890" \
  -d text="Hello from curl"

# {"ok":false,"error_code":400,"description":"Bad Request: chat not found"}
# {"ok":true ,"result":{"from":...,"chat":...,"date":...,"text":"Hello from curl"}}
```


## send text (POST)
```bash
curl -X POST "https://api.telegram.org/bot${T_TOKEN}/sendMessage" \
  -d chat_id="1234567890" \
  -d text="Hello from curl"

# {"ok":false,"error_code":400,"description":"Bad Request: chat not found"}
# {"ok":true ,"result":{"from":...,"chat":...,"date":...,"text":"Hello from curl"}}
```


## send text (Markdown)
```bash
curl "https://api.telegram.org/bot${T_TOKEN}/sendMessage" \
  --data-urlencode "chat_id=1234567890" \
  --data-urlencode "text=*Bold* _italic_ \`code\`" \
  -d parse_mode="MarkdownV2"
```

> Note: `MarkdownV2` requires escaping special characters (`_ * [ ] ( ) ~ \` > # + - = | { } . !`) — if your message has punctuation, use `--data-urlencode` and escape carefully, or switch to `parse_mode=HTML` which is more forgiving:


## send text (HTML)
```bash
curl "https://api.telegram.org/bot${T_TOKEN}/sendMessage" \
  --data-urlencode "chat_id=1234567890" \
  --data-urlencode "text=<b>Bold</b> <i>italic</i>" \
  -d parse_mode="HTML"
```


## send text (JSON)
As JSON body (cleaner for scripts/pipelines)
```bash
curl -s -X POST "https://api.telegram.org/bot${T_TOKEN}/sendMessage" \
  -H "Content-Type: application/json" \
  -d '{
    "chat_id": "1234567890",
    "text": "Deployment finished ✅",
    "parse_mode": "HTML"
  }' | jq
```
