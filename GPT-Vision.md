sample `compose.yaml`
```yaml
services:
  app:
    image: hibobmaster/matrixchatgptbot:latest
    container_name: matrix_chatgpt_bot
    restart: unless-stopped
    # build:
    #   context: .
    #   dockerfile: ./Dockerfile
    env_file:
      - .env
    volumes:
      # use env file or config.json
      # - ./config.json:/app/config.json
      # use touch to create an empty file db, for persist database only
      - ./sync_db:/app/sync_db
      - ./context.db:/app/context.db
      # import_keys path
      # - ./element-keys.txt:/app/element-keys.txt
    networks:
      - matrix_network

networks:
  matrix_network:
```

sample `config.json`
```json
{
  "homeserver": "https://matrix.qqs.tw",
  "user_id": "@lullap:xxxxx.org",
  "password": "xxxxxxxxxxxxxxxxxx",
  "device_id": "MatrixChatGPTBot",
  "openai_api_key": "xxxxxxxxxxxxxxxxxxxxxxxx",
  "gpt_vision_api_endpoint": "https://api.openai.com/v1/chat/completions",
  "gpt_vision_model": "gpt-4-vision-preview"
}
```
sample `.env`
```env
HOMESERVER="https://matrix.xxxxxx.xxxx"
USER_ID="@lullap:xxxxxxxxxxxxx.xxx"
PASSWORD="xxxxxxxxxxxxxxx"
DEVICE_ID="xxxxxxxxxxxxxx"
GPT_VISION_MODEL="llava"
GPT_VISION_API_ENDPOINT="https://localai.xxxxxxx.xxxxxxx/v1/chat/completions"
```

Room Level: quote a image and @bot + {prompt}

![GPT Vision Room Level](https://i.imgur.com/pUaxeps.jpeg)

Thread Level: quote a image with a {prompt}

![GPT Vision Thread Level](https://i.imgur.com/Rw7wy3Y.jpeg)