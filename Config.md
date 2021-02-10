# Creating config

Generating the config is made simple with <https://libdrive-config.netlify.app>

A more in depth tutorial can be found in the [setup wiki](https://github.com/libDrive/libDrive/wiki/Setup#prerequisites)

# Variables glossary

- `access_token`: A secret authorization code given by Google, it expires in 1 hour (libDrive automatically generates a new one)
- `account_list`: A list of accounts formatted in JSON following this format:
```
[{"username": "USERNAME_1", "password": "PASSWORD_1", "pic": "PIC_URL_1", "auth": "xxxxxxxxxxxxxxxxxxxxxxxxxx"}, {"username": "USERNAME_2", "password": "PASSWORD_2", "pic": "PIC_URL_2", "auth": "xxxxxxxxxxxxxxxxxxxxxxxxxx"}]

# username: any string
# password: any string
# pic: any image URL
# auth: randomly generated 50 characters [a-z][0-9]
```
- `category_list`: A list of Google Drive folders to be used by libDrive formatted in JSON following this format:
```
[{"type": "Movies", "name": "NAME_1", "id": "FOLDER_ID_1", "driveId": "DRIVE_ID_1"}, {"type": "TV Shows", "name": "NAME_2", "id": "FOLDER_ID_2", "driveId": "DRIVE_ID_2"}]

# type: any of these 3 options: Movies, TV Shows, Other
# name: any string
# id: the target Google Drive folder ID (you can also use the team drive ID, or 'root')
# driveId: the target team drive ID (use 'root' if targeting a personal drive)
```
- `client_id`: secret token given by Google after creating a Google Developers console project credential
- `client_secret`: secret token given by Google after creating a Google Developers console project credential
- `refresh_token`: secret authorization code given by Google, it never expires and is used to create a new `access_token`
- `secret_key`: any string, it is used as a password to access the admin panel on libDrive
- `tmdb_api_key`: secret token given by TMDB after creating a TMDB API account