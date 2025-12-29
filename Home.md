# Touitomamout wiki

Welcome to the Touitomamout wiki!

## Get started

### Docker

Run with docker (recommended):

Your directory should look like this before running the application:

```tree
touitomamout/
├── docker-compose.yml
├── .env
└── data/
```

Create a `docker-compose.yml` file with the following content:

```yml
services:
  touitomamout:
    container_name: "touitomamout"
    image: ghcr.io/yamada-sexta/touitomamout-next:latest
    restart: unless-stopped
    env_file: ".env"
    environment:
      - DATABASE_PATH=/data/database.sqlite
    volumes:
      - ./data:/data
```

### Run with Bun

Make sure you have [Bun](https://bun.sh/) installed, then run:

```bash
bun run ./src/index.ts
```

### Local Development

```bash
bun --watch ./src/index.ts
```

> This will restart the application automatically on file changes.

## Configuration

You will also need to configure your environment variables. Create a `.env` file in the root directory of the project or set the environment variables in your deployment environment.

Here is an example `.env` file:

```env
#--- 𝕏 (Twitter) Account Credentials (Required Handle, Optional Login) ---#
TWITTER_HANDLE=YourXHandle
# USERNAME and PASSWORD are not required but are recommended for a more stable session.
TWITTER_USERNAME=your_x_username
TWITTER_PASSWORD=YourXPassword

#--- ☁️ Bluesky Credentials (Optional) ---#
# If not set, BLUESKY_INSTANCE defaults to "bsky.social".
BLUESKY_INSTANCE=bsky.social
BLUESKY_IDENTIFIER=your-handle.bsky.social
BLUESKY_PASSWORD=xxxx-xxxx-xxxx-xxxx # Use an app password, not your main password

#--- 🦣 Mastodon Credentials (Optional) ---#
# If not set, MASTODON_INSTANCE defaults to "mastodon.social".
MASTODON_INSTANCE=https://mastodon.social
MASTODON_ACCESS_TOKEN=YourMastodonAccessToken

#--- Ⓜ️ Misskey Credentials (Optional) ---#
MISSKEY_INSTANCE=https://your-instance.net # e.g., misskey.io
MISSKEY_ACCESS_CODE=YourMisskeyApiToken # Generate this in Settings > API

#--- 🇩 Discord Webhook (Optional) ---#
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/1234567890/abcde-fghij
```

Refer to the [Configuration](./Configuration) page for detailed information on setting up environment variables and customizing synchronization settings.
