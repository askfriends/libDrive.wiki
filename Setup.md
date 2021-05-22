- [Local Setup](#local-setup)
- [Heroku Setup](#heroku-setup)
- [Railway Setup](#railway-setup)

# Local setup

## Prerequisites

- Download the latest libDrive server release from [here](https://github.com/libDrive/libDrive/releases/latest)
- A [Google Developers Console](https://console.developers.google.com) API client credentials
  - To make one go to [this link](https://developers.google.com/drive/api/v3/quickstart/python)
  - Then click the `Enable the Drive API` button
  - Name the project anything you want, then click `Next`
  - Wait for the page titled `Configure your OAuth client` to show
  - From the dropdown menu, select `Web Server`> 
  - Then under the `Authorized redirect URIs` field, put the following URL: `https://config.libdrive.tk`
  - Keep note of the `client_id` and `client_secret`
- A [TMDB API](https://www.themoviedb.org/settings/api) key
- [Python 3](https://www.python.org)
- OPTIONAL: Cloudflare worker:
  - A Cloudflare worker is used to mirror streams into Cloudflare's lightning fast proxy, this in most cases will boost the streaming speed for server's with slow internet
  - To make one, go to <https://workers.cloudflare.com> and create an account
  - Then, on the Cloudflare dashboard <https://dash.cloudflare.com>, click the `Create a Worker` button
  - In the script box, put the code found on <https://github.com/libDrive/cloudflare/blob/main/index.js>
  - Name the worker's URL whatever you want and remember it for later
  - Click the `Save and Deploy` button

## Setup

Now that you have all the [prerequisites](#prerequisites) you need to generate a libDrive config.

To generate the config, go to <https://config.libdrive.tk> and go through the sections, filling in the empty fields

After generating the conifg you have 2 options:

1. Save the config into a file named `config.json` in the directory of the libDrive server
2. Create an environment variable named `LIBDRIVE_CONFIG` and set the variable as the config (make sure to use the `One Liner` setting for this option)

Next, run `python -m pip install -r requirements.txt` in the server's directory

Now your server is ready, to start it run `python main.py` from the directory of the libDrive server

The server is now up and running, but it's running locally only on your machine, meaning the public can't access it. If you'd like to share your server publicly, follow these next steps:

Linux/MacOS:

- Run the following in a terminal `python -m gunicorn main:app --timeout 1024`
- You'll also need to make sure the correct ports are being forwarded

Windows:

- Run the following in a terminal `python -m waitress-serve main:app`
- You'll also need to make sure the correct ports are being forwarded

# Heroku setup

## Prerequisites

- A [Google Developers Console](https://console.developers.google.com) API client credentials
  - To make one go to [this link](https://developers.google.com/drive/api/v3/quickstart/python)
  - Then click the `Enable the Drive API` button
  - Name the project anything you want, then click `Next`
  - Wait for the page titled `Configure your OAuth client` to show
  - From the dropdown menu, select `Web Server`> 
  - Then under the `Authorized redirect URIs` field, put the following URL: `https://config.libdrive.tk`
  - Keep note of the `client_id` and `client_secret`
- A [TMDB API](https://www.themoviedb.org/settings/api) key
- OPTIONAL: Cloudflare worker:
  - A Cloudflare worker is used to mirror streams into Cloudflare's lightning fast proxy, when using Heroku, this will boost the streaming speed 30 fold
  - To make one, go to <https://workers.cloudflare.com> and create an account
  - Then, on the Cloudflare dashboard <https://dash.cloudflare.com>, click the `Create a Worker` button
  - In the script box, put the code found on <https://github.com/libDrive/cloudflare/blob/main/index.js>
  - Name the worker's URL whatever you want and remember it for later
  - Click the `Save and Deploy` button

## Setup

Now that you have all the [prerequisites](#prerequisites) you need to generate a libDrive config.

To generate the config, go to <https://config.libdrive.tk> and go through the sections, filling in the empty fields

Now that your config is ready, click the below button to deploy to Heroku, then fill in the `LIBDRIVE_CONFIG` environment variable field with the config you just generated

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/libDrive/heroku)

Click deploy, now you're done!


## Optional steps

Another caveat of Heroku hosting is that the app is volatile, meaning every time the app restarts (which is every 24 hours) all the new data made is reset. This means any metadata gathered is deleted and any updates made to the config is removed. To combat this I have added an option to store the config and metadata in a Google Drive folder. To enable this feature create a Heroku 'config var' named `LIBDRIVE_CLOUD` and set the value to any empty folder's ID. Make sure not to modify any of the files made in it.

# Railway setup

## Prerequisites

- A [Google Developers Console](https://console.developers.google.com) API client credentials
  - To make one go to [this link](https://developers.google.com/drive/api/v3/quickstart/python)
  - Then click the `Enable the Drive API` button
  - Name the project anything you want, then click `Next`
  - Wait for the page titled `Configure your OAuth client` to show
  - From the dropdown menu, select `Web Server`> 
  - Then under the `Authorized redirect URIs` field, put the following URL: `https://config.libdrive.tk`
  - Keep note of the `client_id` and `client_secret`
- A [TMDB API](https://www.themoviedb.org/settings/api) key
- OPTIONAL: Cloudflare worker:
  - A Cloudflare worker is used to mirror streams into Cloudflare's lightning fast proxy, when using Heroku, this will boost the streaming speed 30 fold
  - To make one, go to <https://workers.cloudflare.com> and create an account
  - Then, on the Cloudflare dashboard <https://dash.cloudflare.com>, click the `Create a Worker` button
  - In the script box, put the code found on <https://github.com/libDrive/cloudflare/blob/main/index.js>
  - Name the worker's URL whatever you want and remember it for later
  - Click the `Save and Deploy` button

## Setup

Now that you have all the [prerequisites](#prerequisites) you need to generate a libDrive config.

To generate the config, go to <https://config.libdrive.tk> and go through the sections, filling in the empty fields

Now that your config is ready, click the below button to deploy to Railway, then fill in the `LIBDRIVE_CONFIG` environment variable field with the config you just generated

[![Deploy](https://railway.app/button.svg)](https://railway.app/new/template?template=https%3A%2F%2Fgithub.com%2FlibDrive%2Frailway&envs=LIBDRIVE_CONFIG%2CLIBDRIVE_VERSION%2CLIBDRIVE_CLOUD&optionalEnvs=LIBDRIVE_VERSION%2CLIBDRIVE_CLOUD&LIBDRIVE_CONFIGDesc=Create+this+through+the+config+generator%3A+https%3A%2F%2Fconfig.libdrive.tk&LIBDRIVE_VERSIONDesc=The+tag+version+or+latest.+Correct+usage%3A+%27v1.2.9%27+or+%27latest%27&LIBDRIVE_CLOUDDesc=Any+Google+Drive+folder+ID%2C+it+will+be+used+to+store+the+config+and+generated+metadata+&LIBDRIVE_CONFIGDefault=%7B+++++%22access_token%22%3A+%22%22%2C+++++%22account_list%22%3A+%5B%5D%2C+++++%22arcio%22%3A+%22dev%22%2C+++++%22auth%22%3A+true%2C+++++%22build_interval%22%3A+120%2C+++++%22build_type%22%3A+%22hybrid%22%2C+++++%22category_list%22%3A+%5B%5D%2C+++++%22client_id%22%3A+%22%22%2C+++++%22client_secret%22%3A+%22%22%2C+++++%22cloudflare%22%3A+%22%22%2C+++++%22refresh_token%22%3A+%22%22%2C+++++%22secret_key%22%3A+%22%22%2C+++++%22tmdb_api_key%22%3A+%22%22%2C+++++%22token_expiry%22%3A+%22%22%2C+++++%22transcoded%22%3A+false%2C+++++%22signup%22%3A+false+%7D)

Click deploy, now you're done!
