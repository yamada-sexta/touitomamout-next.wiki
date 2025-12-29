# Configuration

To configure the application, you must define the environment variables listed below. They are categorized by their function: source configuration, destination platforms, synchronization rules, and system settings.

## Twitter (Source)

These variables configure the Twitter account used as the source for synchronization.

| Variable                    | Default | Description                                               |
| :-------------------------- | :-----: | :-------------------------------------------------------- |
| `TWITTER_HANDLE` (Required) |   N/A   | The Twitter username to sync posts from.                  |
| `TWITTER_USERNAME`          |   N/A   | The username for authenticating with the Twitter scraper. |
| `TWITTER_PASSWORD`          |   N/A   | The password for authenticating with the Twitter scraper. |

> **Important Notes:**
>
> - **Authentication:** While `TWITTER_USERNAME` and `TWITTER_PASSWORD` are optional, they are **highly recommended**. Without authentication, synchronization may be severely rate-limited or non-functional.
> - **Account Safety:** Using a dedicated secondary "burner" account for authentication is advised to mitigate risks associated with automated scraping.
> - **MFA Limitations:** Accounts with Multi-Factor Authentication (MFA) enabled cannot be used, as the scraper does not support MFA verification.

## Destination Platforms

Configure the credentials for the platforms you wish to sync to.

### Mastodon

| Variable                |      Default      | Description                                              |
| :---------------------- | :---------------: | :------------------------------------------------------- |
| `MASTODON_INSTANCE`     | `mastodon.social` | The Mastodon instance domain (e.g., `mstdn.social`).     |
| `MASTODON_ACCESS_TOKEN` |        N/A        | The access token required to authenticate sync requests. |

> **How to obtain an Access Token:**
>
> 1. Go to your instance's application settings: `https://{yourinstance.tld}/settings/applications/new`.
> 2. Create a new application with the following scopes:
>    - `read:accounts`: To retrieve your account details.
>    - `write:media`: To upload media files.
>    - `write:statuses`: To publish posts (toots).
>    - `write:accounts`: To update profile information.
> 3. Copy the generated token and assign it to `MASTODON_ACCESS_TOKEN`.

### Bluesky

| Variable             |    Default    | Description                                                     |
| :------------------- | :-----------: | :-------------------------------------------------------------- |
| `BLUESKY_INSTANCE`   | `bsky.social` | The Bluesky instance domain.                                    |
| `BLUESKY_IDENTIFIER` |      N/A      | The Bluesky handle (e.g., `user.bsky.social`) or email address. |
| `BLUESKY_PASSWORD`   |      N/A      | The Bluesky password or App Password.                           |

> **Recommendation:**
> It is strongly recommended to use an **App Password** instead of your main account password to prevent credentials from leaking.
>
> You can generate an App Password by navigating to `Settings -> Privacy and security -> App passwords`.

### Misskey

| Variable              | Default | Description                                   |
| :-------------------- | :-----: | :-------------------------------------------- |
| `MISSKEY_INSTANCE`    |   N/A   | The Misskey instance domain.                  |
| `MISSKEY_ACCESS_CODE` |   N/A   | The API access token for the Misskey account. |

> **How to obtain an Access Token:**
> Navigate to `Settings -> Service integration -> API`. Ensure the token has permissions to upload media and publish posts.

### Discord (Webhook)

| Variable              | Default | Description                               |
| :-------------------- | :-----: | :---------------------------------------- |
| `DISCORD_WEBHOOK_URL` |   N/A   | The full Webhook URL provided by Discord. |

> **How to obtain a Webhook URL:**
>
> 1. In the Discord desktop app, select the target channel and click the gear icon (`Edit Channel`).
> 2. Navigate to `Integrations -> Webhooks -> New Webhook`.
> 3. Select the newly created webhook and click `Copy Webhook URL`.

## Synchronization Settings

These variables control the scope of data synchronization.

| Variable                   | Default | Description                                                         |
| :------------------------- | :-----: | :------------------------------------------------------------------ |
| `SYNC_MASTODON`            | `true`  | Enables synchronization to Mastodon.                                |
| `SYNC_BLUESKY`             | `true`  | Enables synchronization to Bluesky.                                 |
| `SYNC_POSTS`               | `true`  | Enables synchronization of posts/tweets.                            |
| `SYNC_PROFILE_NAME`        | `true`  | Enables synchronization of the profile display name.                |
| `SYNC_PROFILE_DESCRIPTION` | `true`  | Enables synchronization of the biography/description.               |
| `SYNC_PROFILE_PICTURE`     | `true`  | Enables synchronization of the profile avatar.                      |
| `SYNC_PROFILE_HEADER`      | `true`  | Enables synchronization of the profile banner image.                |
| `BACKDATE_BLUESKY_POSTS`   | `true`  | Sets the creation date on Bluesky to match the original tweet date. |

## System & Daemon Configuration

These settings control the application's runtime behavior and local storage.

| Variable                 |     Default     | Description                                                                                                                                   |
| :----------------------- | :-------------: | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| `DAEMON`                 |     `true`      | Set to `true` to run continuously at intervals; set to `false` for a single execution.                                                        |
| `SYNC_FREQUENCY_MIN`     |      `30`       | The interval (in minutes) between synchronization, effective only when `DEMON` is set to true                                                 |
| `DATABASE_PATH`          |  `data.sqlite`  | The file path for the local SQLite database used to track sync state.                                                                         |
| `TOUITOMAMOUT_DEBUG`     |     `false`     | Enables verbose debug logging for troubleshooting.                                                                                            |
| `MAX_CONSECUTIVE_CACHED` |       `2`       | Maximum number of consecutive cached posts before forcing a sync check.                                                                       |
| `FORCE_SYNC_POSTS`       |     `false`     | Forces synchronization of posts even if they were previously synced.                                                                          |
| `HANDLE_RETWEETS`        |    `repost`     | How to handle retweets: `embed` (quote), `repost` (boost/repost), or `none` (skip).                                                           |
| `X_EMB_FIX`              | `fxtwitter.com` | Twitter embed fix service to use: `vxtwitter.com`, `fxtwitter.com`, or `fixupx.com`.                                                          |
| `BSKY_EMB_FIX`           |  `fxbsky.app`   | Bluesky embed fix service to use.                                                                                                             |
| `CRON_JOB_SCHEDULE`      |     (none)      | Cron expression for scheduling jobs. Leave empty to disable cron mode. When set it overwrites `SYNC_FREQUENCY_MIN` |
| `HISTORICAL_SYNC_LIMIT`  |   (unlimited)   | Maximum number of historical posts to sync. Set to a number to limit backfill.                                                                |

## Multi-Account Setup

Touitomamout-next supports synchronizing multiple Twitter accounts to different destination platforms. To set up multiple accounts, you can duplicate the environment variable blocks for each account, appending a numerical suffix to the variable names for each additional account.

- The first account uses variables with no number suffix.
- The second account uses variables with the suffix 1.
- The third account uses variables with the suffix 2, and so on.

You can mix and match which platforms each account posts as well.

It might be a bit confusing to just read about it, so here is a sample `.env` file for three accounts:

```env
# FIRST ACCOUNT (0)
TWITTER_HANDLE=FirstXHandle
# This account will post to Bluesky and Discord
BLUESKY_IDENTIFIER=first-handle.bsky.social
BLUESKY_PASSWORD=xxxx-xxxx-xxxx-xxxx
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/111111111/xxxxxxxxxx

# SECOND ACCOUNT (1)
TWITTER_HANDLE1=SecondXHandle
# This account will post to Mastodon (using the default instance: mastodon.social)
MASTODON_ACCESS_TOKEN1=yyyyyyyyyyyyyyyyyy

# THIRD ACCOUNT (2)
TWITTER_HANDLE2=ThirdXHandle
# This account will post to Misskey
MISSKEY_INSTANCE2=https://misskey.io
MISSKEY_ACCESS_CODE2=zzzzzzzzzzzzzzzzzzzzzz
```
