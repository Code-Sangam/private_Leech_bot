# Technology Stack

## Core Framework & Language

- **Language**: Python 3
- **Telegram Framework**: Pyrogram (async)
- **Async Runtime**: uvloop for enhanced async performance
- **Scheduler**: APScheduler for background tasks

## Key Dependencies

- **Download Engines**: aria2c, qBittorrent, yt-dlp, mega.py
- **Cloud Integration**: google-api-python-client, rclone
- **Database**: MongoDB (via motor/pymongo)
- **Web Server**: Flask + Gunicorn with gevent workers
- **File Processing**: 7-zip, ffmpeg
- **HTTP**: aiohttp, httpx, requests

## Deployment

- **Containerization**: Docker with multi-arch support (amd64, arm64/v8, arm/v7)
- **Base Image**: mysterysd/wzmlx:latest
- **Orchestration**: docker-compose

## Common Commands

### Local Development
```bash
# Install dependencies
pip3 install -r requirements.txt

# Run bot
python3 -m bot
```

### Docker Deployment
```bash
# Build and run
docker-compose up --build

# Stop
docker-compose stop

# View logs
docker-compose logs -f
```

### Configuration
- Environment variables in `config.env` (copy from `config_sample.env`)
- Remove `_____REMOVE_THIS_LINE_____=True` before deployment
- Required: BOT_TOKEN, OWNER_ID, TELEGRAM_API, TELEGRAM_HASH

## Architecture Notes

- Async-first design using asyncio/uvloop
- Background processes: aria2c daemon, qBittorrent-nox, gunicorn web server
- Port usage: 80 (web UI for torrent selection), 8080 (rclone serve), 6800 (aria2 RPC), 8090 (qBittorrent)
