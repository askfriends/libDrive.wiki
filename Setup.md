## Local setup

### Prerequisites

- A [Google Developers Console](https://console.developers.google.com) API client credentials
  - To make one go to [this link](https://developers.google.com/drive/api/v3/quickstart/python)
  - Then click the `Enable the Drive API` button
  - Name the project anything you want, then click `Next`
  - Wait for the page titled `Configure your OAuth client` to show
  - From the dropdown menu, select `Web Server`> 
  - Then under the `Authorized redirect URIs` field, put the following URL: `https://libdrive-config.netlify.app`
  - Keep note of the `client_id` and `client_secret`
- A [TMDB API](https://www.themoviedb.org/settings/api) key
- [Python 3](https://www.python.org)

### Setup

Now that you have all the [prerequisites](#prerequisites) you need to generate a libDrive config.

To generate the config, go to <https://libdrive-config.netlify.app> and go through the sections, filling in the empty fields

After generating the conifg you have 2 options:

1. Save the config into a file named `config.env` in the directory of the libDrive local server
2. Create an environment variable named `LIBDRIVE_CONFIG` and set the variable as the config (make sure to use the `One Liner` setting for this option)

Now your server is ready, to start it run `python main.py`

Note: This is not a production build and will only work locally. To create a production build consider using a WSGI such as [Gunicorn](https://gunicorn.org/) (if you're on Windows Gunicorn will not work) and port forwarding

## Heroku setup

### Prerequisites

- A [Google Developers Console](https://console.developers.google.com) API client credentials
  - To make one go to [this link](https://developers.google.com/drive/api/v3/quickstart/python)
  - Then click the `Enable the Drive API` button
  - Name the project anything you want, then click `Next`
  - Wait for the page titled `Configure your OAuth client` to show
  - From the dropdown menu, select `Web Server`> 
  - Then under the `Authorized redirect URIs` field, put the following URL: `https://libdrive-config.netlify.app`
  - Keep note of the `client_id` and `client_secret`
- A [TMDB API](https://www.themoviedb.org/settings/api) key

### Setup

Now that you have all the [prerequisites](#prerequisites) you need to generate a libDrive config.

To generate the config, go to <https://libdrive-config.netlify.app> and go through the sections, filling in the empty fields

Now that your config is ready, click the below button to deploy to Heroku, then fill in the `LIBDRIVE_CONFIG` environment variable field with the config you just generated

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/libDrive/heroku)

Click deploy, now you're done!

I recommend adding your Heroku app to **[Kaffeine](https://kaffeine.herokuapp.com/)**, which will ping your app every 30 minutes to prevent it from sleeping (Heroku automatically puts your app to sleep after inactivity)