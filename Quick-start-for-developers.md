## Installation

- Clone this repo :
```bash
$ git clone https://github.com/SamR1/python-twootfeed.git
```

- Install Python virtualenv and packages
```bash
$ cd python-twootfeed
$ make install
```

- Fill in fields for the client(s) you will use in **python-twootfeed/config.yml** (see next step for API keys).

- Get API Keys
    - for **Twitter** : see https://apps.twitter.com  
    copy/paste the Twitter API key values in **config.yml** file ('_consumerKey_' and '_consumerSecret_')
    - for **Mastodon** : see [Python wrapper for the Mastodon API](https://mastodonpy.readthedocs.io/)  
    use the included script which will register your app and prompt you to log in, creating the credential files for you.
    ```bash
    $ make create-mastodon-cli
    ```

- Start the server
```bash
$ make serve
```

## Test
```bash
$ make test
```