# Mohawwil | مُحَوِّل

Arabic Telegram bot for file conversion, OCR, PDF, image, audio and video processing.

## Documentation

See the [Arabic project guide](mohawwil/README.md) for features and configuration.

## Quick start

```bash
cd mohawwil
cp ../.env.example .env
# Configure your token locally before starting.
docker compose up -d --build
```

Never commit your token or user files. See [security policy](SECURITY.md).

This project processes untrusted files; deploy with isolation and resource limits. Production security has not been independently verified.
