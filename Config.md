# Creating config

Generating the config is made simple with <https://libdrive-config.netlify.app>

A more in depth tutorial can be found in the [setup wiki](https://github.com/libDrive/libDrive/wiki/Setup#prerequisites)

# Config example

```
{
    "access_token": "xxxxxxxxxxxxxxxxxxxxxxxxxx",
    "account_list": [
        {
            "username": "USER_1",
            "password": "PASS_1",
            "pic": "https://i.ibb.co/3WNmpb0/Logo.png",
            "auth": "z1w5o1na3v843um9ktr2km9et0shx1ebgh4dmfgorth6ivao71"
        },        {
            "username": "USER_2",
            "password": "PASS_2",
            "pic": "https://i.ibb.co/3WNmpb0/Logo.png",
            "auth": "q59pl7melx3qy3ikj2w38pxp2cpz5tkgfn9o9sxvyrv5hfk6yx"
        },
    ],
    "build_interval": 120
    "category_list": [
        {
            "type": "Movies",
            "name": "Films",
            "id": "xxxxxxxxxxxxxxxxxxxxx",
            "driveId": "xxxxxxxxxxx"
        },
        {
            "type": "TV Shows",
            "name": "TV Series",
            "id": "root",
            "driveId": "root"
        },
    ],
    "client_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "client_secret": "xxxxxxxxxxxxxxxx",
    "cloudflare": "https://example.example.workers.dev",
    "refresh_token": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "secret_key": "example",
    "tmdb_api_key": "xxxxxxxxxxxxxxxxxxxxxxxxxx",
    "token_expiry": "2021-02-12 08:14:15.250655"
}
```

# Variables glossary

- `access_token`: a secret authorization code given by Google, it expires in 1 hour (libDrive automatically generates a new one)
- `account_list`: a list of accounts formatted in JSON following this format:
```
[{"username": "USERNAME_1", "password": "PASSWORD_1", "pic": "PIC_URL_1", "auth": "xxxxxxxxxxxxxxxxxxxxxxxxxx"}, {"username": "USERNAME_2", "password": "PASSWORD_2", "pic": "PIC_URL_2", "auth": "xxxxxxxxxxxxxxxxxxxxxxxxxx"}]

# username: any string
# password: any string
# pic: any image URL
# auth: randomly generated 50 characters [a-z][0-9]
```
- `build_interval`: the minimum time between automatic rebuilding of metadata (in minutes)
- `category_list`: a list of Google Drive folders to be used by libDrive formatted in JSON following this format:
```
[{"type": "Movies", "name": "NAME_1", "id": "FOLDER_ID_1", "driveId": "DRIVE_ID_1"}, {"type": "TV Shows", "name": "NAME_2", "id": "FOLDER_ID_2", "driveId": "DRIVE_ID_2"}]

# type: any of these 3 options: Movies, TV Shows, Other
# name: any string
# id: the target Google Drive folder ID (you can also use the team drive ID, or 'root')
# driveId: the target team drive ID (use 'root' if targeting a personal drive)
```
- `client_id`: secret token given by Google after creating a Google Developers console project credential
- `client_secret`: secret token given by Google after creating a Google Developers console project credential
- `cloudflare`: a cloudflare worker URL used to mirror streams into cloudflare's lightning fast proxy #optional
- `refresh_token`: secret authorization code given by Google, it never expires and is used to create a new `access_token`
- `secret_key`: any string, it is used as a password to access the admin panel on libDrive
- `tmdb_api_key`: secret token given by TMDB after creating a TMDB API account