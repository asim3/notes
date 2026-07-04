# On-premise

## localhost
```bash
docker run -d \
  --name telegram-bot-api \
  -p 8081:8081 \
  -v /data/telegram-bot-api:/var/lib/telegram-bot-api \
  aiogram/telegram-bot-api:latest \
  --api-id=<your_api_id> \
  --api-hash=<your_api_hash> \
  --local


curl -X POST "https://api.telegram.org/bot<TOKEN>/logOut"

# localhost
curl -X POST "http://localhost:8081/bot<TOKEN>/getMe"
```

