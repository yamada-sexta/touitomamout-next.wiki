# Touitomamout Wiki

Welcome to the Touitomamout wiki.

This page explains the main ways to run Touitomamout and how to configure it.

## Getting Started

### Run with Docker (recommended)

Run Touitomamout using Docker for the simplest, most reproducible setup.

Your directory should look like this before starting the application:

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

### Run with Binary Release

Download the latest binary from the
[releases page](https://github.com/yamada-sexta/touitomamout-next/releases).

#### Linux / macOS

Make the file executable:

```sh
chmod +x ./touitomamout-[platform]-[arch]
```

Create a `.env` file similar to the Docker example, or set the
corresponding environment variables in your shell.

Then run:

```sh
./touitomamout-[platform]-[arch]
```

#### Windows

Create a `.env` file in the same directory as the downloaded binary,
similar to the Docker example, or set the corresponding environment
variables in your system.

Then double click to execute or run the `.exe` from PowerShell or Command Prompt:

```powershell
./touitomamout-windows-[arch].exe
```

### Local Development

First, make sure you have [Bun](https://bun.sh/) installed.

Then clone this repository and install dependencies:

```sh
git clone https://github.com/yamada-sexta/touitomamout-next.git
cd ./touitomamout-next
bun i
```

Finally, run the program from source:

```sh
bun dev
```

## Configuration

Touitomamout uses environment variables to connect to social platforms
and optional integrations. Create a `.env` file in the root directory
of the project (or configure these in your deployment environment).

Example `.env`:

```env
#--- 𝕏 (Twitter) Account Credentials (Required Handle, Optional Login) ---#
TWITTER_HANDLE=YourXHandle
# USERNAME and PASSWORD are not required but are recommended for a more stable session.
TWITTER_USERNAME=your_x_username
TWITTER_PASSWORD=YourXPassword

# Optional text appended to posts from the first account.
# Keep hashtag values quoted so they are not parsed as comments.
POST_APPEND="#example #hashtags"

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

#--- 🅣 Tumblr Credentials (Optional) ---#
TUMBLR_CONSUMER_KEY=YourTumblrConsumerKey
TUMBLR_CONSUMER_SECRET=YourTumblrConsumerSecret
TUMBLR_TOKEN=YourTumblrOAuthToken
TUMBLR_TOKEN_SECRET=YourTumblrOAuthTokenSecret
```

Refer to the [Configuration](./Configuration) page for detailed
information on available options, recommended values, and
customization of synchronization settings.
