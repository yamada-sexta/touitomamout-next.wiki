# Environment Variables

To configure the application, you must provide environment variables. Below is a comprehensive list of all available configuration options, categorized by usage.

## Twitter (Source)

These variables configure the Twitter account used as the source for synchronization.

| Variable | Default | Description |
| :--- | :---: | :--- |
| `TWITTER_HANDLE` (Required) | N/A | The Twitter username you wish to sync posts from. |
| `TWITTER_USERNAME` | N/A | The username used to authenticate with the Twitter scraper. |
| `TWITTER_PASSWORD` | N/A | The password used to authenticate with the Twitter scraper. |

> **Note:** While `TWITTER_USERNAME` and `TWITTER_PASSWORD` are technically optional, they are **highly recommended**. Without authentication, synchronization may be severely rate-limited or non-functional. Using a secondary "burner" account for authentication is advised.

## Destination Platforms

Configure the credentials for the platforms you wish to sync to.

### Mastodon

| Variable | Default | Description |
| :--- | :---: | :--- |
| `MASTODON_INSTANCE` | `mastodon.social` | The Mastodon instance domain (e.g., `mstdn.social`). |
| `MASTODON_ACCESS_TOKEN` | N/A | The access token required to authenticate sync requests. |

### Bluesky

| Variable | Default | Description |
| :--- | :---: | :--- |
| `BLUESKY_INSTANCE` | `bsky.social` | The Bluesky instance domain. |
| `BLUESKY_IDENTIFIER` | N/A | The Bluesky user handle (e.g., `user.bsky.social`) or email. |
| `BLUESKY_PASSWORD` | N/A | The Bluesky password. An [App Password](https://bsky.app/settings/app-passwords) is recommended. |

### Misskey

| Variable | Default | Description |
| :--- | :---: | :--- |
| `MISSKEY_INSTANCE` | N/A | The Misskey instance domain. |
| `MISSKEY_ACCESS_CODE` | N/A | The API access token for the Misskey account. |

### Discord (Webhook)

| Variable | Default | Description |
| :--- | :---: | :--- |
| `DISCORD_WEBHOOK_URL` | N/A | The full Webhook URL provided by Discord. |

## Synchronization Settings

These variables control which data is synchronized.

| Variable | Default | Description |
| :--- | :---: | :--- |
| `SYNC_MASTODON` | `true` | Enable or disable synchronization to Mastodon. |
| `SYNC_BLUESKY` | `true` | Enable or disable synchronization to Bluesky. |
| `SYNC_POSTS` | `true` | Enable or disable the synchronization of posts/tweets. |
| `SYNC_PROFILE_NAME` | `true` | Automatically sync the profile display name. |
| `SYNC_PROFILE_DESCRIPTION` | `true` | Automatically sync the profile biography/description. |
| `SYNC_PROFILE_PICTURE` | `true` | Automatically sync the profile avatar. |
| `SYNC_PROFILE_HEADER` | `true` | Automatically sync the profile banner image. |
| `BACKDATE_BLUESKY_POSTS` | `true` | If true, sets the creation date on Bluesky to match the original tweet date. |

## System & Daemon Configuration

These settings control the application's runtime behavior, specifically when running via Docker or as a background service.

| Variable | Default | Description |
| :--- | :---: | :--- |
| `DAEMON` | `true` | Set to `true` to keep the process running and syncing at intervals. Set to `false` for a single execution. |
| `SYNC_FREQUENCY_MIN` | `30` | The interval (in minutes) between synchronization checks when running in daemon mode. |
| `API_RATE_LIMIT` | `30` | The maximum number of requests allowed per defined period. |
| `DATABASE_PATH` | `data.sqlite` | The file path for the local SQLite database used to track sync state. |
| `SYNC_DRY_RUN` | `false` | If `true`, the application processes data but does not post to destination platforms. |
| `TOUITOMAMOUT_DEBUG` | `false` | Enables verbose debug logging. |

