# disbot

A Discord bot for a community server, with a Django companion site for sign-up.

## Bot (`discord_bot/`, disnake)

- **Music:** `play` (also `играй` / `пуск`) streams audio from a search or URL with yt-dlp and FFmpeg;
  `queue`, `skip`, `remove <n>`, `seek <seconds>`, `stop`
- **General:** `ping`, `info` (lists all commands), and a `/user` slash command

## Web (`web/`, Django)

- Sign in with Discord (OAuth2) and join the server from the site
- A form that links a member's Minecraft profile
- Payment pages (checkout, success, cancel) with background jobs on Celery + Redis

## Run

```bash
pip install -r requirements.txt
cp .env.example .env            # TOKEN, SECRET_KEY, CLIENT_ID, CLIENT_SECRET
python discord_bot/discord_bot.py
python web/manage.py migrate && python web/manage.py runserver
```

FFmpeg must be installed for music playback. Messages and comments are in Russian.

## License

MIT
