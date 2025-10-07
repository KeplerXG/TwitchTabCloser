# Twitch Tab Closer

Automatically closes Twitch tabs when streamers go offline. Lightweight, fast, and built for creators, viewers, and multitaskers.

## Features
- Detects when Twitch streamers go offline
- Closes their tab after a short delay (default: 10 seconds)
- Logs each closure event for review
- Popup UI with event log viewer
- No configuration needed—just install and go

## How It Works
- Monitors tab updates for Twitch URLs
- Uses Twitch’s public API to check stream status
- Schedules tab closure only if the streamer is offline
- Skips non-channel pages like directory, videos, or clips

## Privacy
See [PRIVACY.md]([PRIVACY.md](https://github.com/KeplerXG/TwitchTabCloser/blob/main/Privacy.md)) for details. This extension does not collect or transmit any personal data.

## License
MIT
