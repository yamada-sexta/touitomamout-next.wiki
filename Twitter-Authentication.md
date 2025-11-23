# Twitter Authentication

Touitomamout utilizes the [Twitter Scraper](https://github.com/the-convocation/twitter-scraper) project to retrieve data from Twitter.

While it is technically possible to use Touitomamout without providing a Twitter username and password, the data accessible to unauthenticated users is severely restricted. To ensure full functionality, we **highly** recommend providing Twitter credentials.

> **Recommendation:** We strongly advise using a **secondary or disposable account** rather than your primary personal or business account.

## Two-Factor Authentication (2FA) Limitations

The underlying scraper is unable to process the verification codes required by Two-Factor Authentication (2FA). Consequently, Touitomamout cannot operate if the provided account requires a second step for login.

To use this tool, you must provide credentials for an account where **2FA is disabled**.

* **Note:** This includes SMS verification, Google Authenticator, Dashlane, and any other authenticator applications. These features must be turned off for the designated account.

## Account Security and Risk Disclaimer

Touitomamout operates using a data retrieval process known as scraping. Technically, the [Twitter Scraper](https://github.com/the-convocation/twitter-scraper) accesses the same endpoints as the official Twitter web application. This allows the tool to retrieve data without cost, simulating the behavior of a regular user browsing the website.

However, this method is unofficial and operates outside of Twitter's standard API agreements. Please be aware of the following risks:

* **Service Stability:** Twitter frequently updates its platform, which may result in temporary API limits or connectivity issues for scrapers.
* **Account Status:** Because automated scraping may violate platform Terms of Service, there is a risk that Twitter may restrict, shadowban, or suspend the account used for this purpose.

While the project maintainers have not experienced account suspensions to date, we cannot guarantee the safety of any account used with this software. **Proceed with caution and use a dedicated secondary account to mitigate these risks.**
