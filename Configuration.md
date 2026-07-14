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

### Tumblr

| Variable                 | Default | Description                                 |
| :----------------------- | :-----: | :------------------------------------------ |
| `TUMBLR_CONSUMER_KEY`    |   N/A   | The OAuth consumer key for your Tumblr app. |
| `TUMBLR_CONSUMER_SECRET` |   N/A   | The OAuth consumer secret for your app.     |
| `TUMBLR_TOKEN`           |   N/A   | The OAuth access token for the target blog. |
| `TUMBLR_TOKEN_SECRET`    |   N/A   | The OAuth access-token secret for the blog. |

A destination is enabled when all of its required credentials are present. Mastodon can also be explicitly disabled with `SYNC_MASTODON=false`.

## Synchronization Settings

These variables control the scope of data synchronization.

| Variable                     |  Default   | Description                                                                                  |
| :--------------------------- | :--------: | :------------------------------------------------------------------------------------------- |
| `SYNC_MASTODON`              |   `true`   | Enables synchronization to Mastodon when its credentials are configured.                     |
| `SYNC_BLUESKY`               |   `true`   | Legacy setting currently not enforced; omit Bluesky credentials to disable that destination. |
| `SYNC_POSTS`                 |   `true`   | Enables synchronization of posts/tweets.                                                     |
| `SYNC_RETWEETS`              |   `true`   | Includes retweets. Set to `false` to skip them before destination handling.                  |
| `HANDLE_RETWEETS`            |  `repost`  | Controls retweets on destinations: `repost`, `embed`, or `none`.                             |
| `POST_APPEND`                |   (none)   | Appends account-specific text to newly mirrored post text, separated by a blank line.        |
| `POST_BREAK`                 | whitespace | Regular-expression pattern used to recognize boundaries when splitting an over-length post.  |
| `SYNC_PROFILE_NAME`          |   `true`   | Enables synchronization of the profile display name.                                         |
| `SYNC_PROFILE_DESCRIPTION`   |   `true`   | Enables synchronization of the biography/description.                                        |
| `SYNC_PROFILE_PICTURE`       |   `true`   | Enables synchronization of the profile avatar.                                               |
| `FORCE_SYNC_PROFILE_PICTURE` |  `false`   | Uploads the profile avatar even when the cached image has not changed.                       |
| `SYNC_PROFILE_HEADER`        |   `true`   | Enables synchronization of the profile banner image.                                         |
| `FORCE_SYNC_PROFILE_HEADER`  |  `false`   | Uploads the profile banner even when the cached image has not changed.                       |
| `BACKDATE_BLUESKY_POSTS`     |   `true`   | Uses the original tweet date for mirrored Bluesky posts.                                     |

### Appending Text to Posts

Use `POST_APPEND` to add a standard string, such as a set of hashtags, to the end of newly mirrored post text:

```env
POST_APPEND="#example #hashtags"
```

- Touitomamout trims whitespace around the configured value and inserts a blank line between the original text and the appended text.
- Quote values containing `#`; otherwise, an environment-file parser may treat the hashtags as comments.
- The appended text participates in normal platform length handling. If a post must be split, it appears at the end of the final text chunk.
- Media-only posts use the appended text as their post text.
- Embedded quoted-post content is not modified. Native reposts/reblogs do not gain text because they republish an existing destination post.
- The setting applies to posts mirrored after it is configured; it does not edit posts that were already synchronized.

`POST_APPEND` follows the same account-numbering convention as destination credentials. There is no global fallback between accounts: use `POST_APPEND` for the first account, `POST_APPEND1` for the second, `POST_APPEND2` for the third, and so on.

## System & Daemon Configuration

These settings control the application's runtime behavior and local storage.

| Variable                 |     Default     | Description                                                                                                                   |
| :----------------------- | :-------------: | :---------------------------------------------------------------------------------------------------------------------------- |
| `DAEMON`                 |     `true`      | Set to `true` to run continuously at intervals; set to `false` for a single execution.                                        |
| `SYNC_FREQUENCY_MIN`     |      `30`       | The interval (in minutes) between synchronization, effective only when `DAEMON` is `true` and no cron schedule is configured. |
| `DATABASE_PATH`          |  `data.sqlite`  | The file path for the local SQLite database used to track sync state.                                                         |
| `TOUITOMAMOUT_DEBUG`     |     `false`     | Enables verbose debug logging for troubleshooting.                                                                            |
| `MAX_CONSECUTIVE_CACHED` |       `2`       | Stops the current scan after this many consecutive already-cached posts.                                                      |
| `FORCE_SYNC_POSTS`       |     `false`     | Rechecks posts marked as synced; destination caches can still skip posts already created there.                               |
| `CRON_JOB_SCHEDULE`      |     (none)      | Cron expression for scheduling jobs. When set, cron scheduling takes precedence over daemon intervals.                        |
| `HISTORICAL_SYNC_LIMIT`  |   (unlimited)   | Maximum number of posts examined during the first sync after startup.                                                         |
| `X_EMB_FIX`              | `fxtwitter.com` | Domain used for fallback X post embeds: `fxtwitter.com`, `vxtwitter.com`, or `fixupx.com`.                                    |

## Multi-Account Setup

Touitomamout-next supports synchronizing multiple Twitter accounts to different destination platforms. Account-specific variables are `TWITTER_HANDLE`, `POST_APPEND`, and all destination credential variables. Duplicate those variables for each account and append a numerical suffix for each additional account.

Source login variables (`TWITTER_USERNAME` and `TWITTER_PASSWORD`) and synchronization/system settings remain global and do not receive an account suffix.

- The first account uses variables with no number suffix.
- The second account uses variables with the suffix 1.
- The third account uses variables with the suffix 2, and so on.
- Account numbers must be contiguous; do not define `TWITTER_HANDLE2` without also defining `TWITTER_HANDLE1`.
- An account only uses its own `POST_APPEND` value. For example, `POST_APPEND` is not inherited by the account configured with `TWITTER_HANDLE1`.

You can mix and match which platforms each account posts as well.

It might be a bit confusing to just read about it, so here is a sample `.env` file for three accounts:

```env
# FIRST ACCOUNT (0)
TWITTER_HANDLE=FirstXHandle
POST_APPEND="#firstAccount"
# This account will post to Bluesky and Discord
BLUESKY_IDENTIFIER=first-handle.bsky.social
BLUESKY_PASSWORD=xxxx-xxxx-xxxx-xxxx
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/111111111/xxxxxxxxxx

# SECOND ACCOUNT (1)
TWITTER_HANDLE1=SecondXHandle
POST_APPEND1="#secondAccount"
# This account will post to Mastodon (using the default instance: mastodon.social)
MASTODON_ACCESS_TOKEN1=yyyyyyyyyyyyyyyyyy

# THIRD ACCOUNT (2)
TWITTER_HANDLE2=ThirdXHandle
# POST_APPEND2 is intentionally omitted, so this account gets no appended text.
# This account will post to Misskey
MISSKEY_INSTANCE2=https://misskey.io
MISSKEY_ACCESS_CODE2=zzzzzzzzzzzzzzzzzzzzzz
```
