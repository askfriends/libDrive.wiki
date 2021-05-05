# Creating config

Generating the config is made simple with <https://config.libdrive.tk>

A more in depth tutorial can be found in the [setup wiki](https://github.com/libDrive/libDrive/wiki/Setup#prerequisites)

# Config example (NOT A GOOD SAMPLE TO USE ON YOUR CONFIG, THIS CONFIG DISPLAYS ALL VARIABLES EVEN OPTIONAL ONES)

```
{
    "access_token": "ya29.8m7D5u06BYsztiPNGlj-m3hsVdjNLUMdA42qplhmABgdrMGB3tb1cviLSJ_iwQQ64Fn2DuIh5S7LCShHJuNpHvzhtR6Z8Bxy2YV-LsnQPavesoQ98Qk0ixAT3eZNHIgku4AuReikwHsMxRxXiP9qWJBAo2QRZfx4",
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
            "auth": "q59pl7melx3qy3ikj2w38pxp2cpz5tkgfn9o9sxvyrv5hfk6yx",
            "whitelist": ["root"]
        },
    ],
    "arcio": "4Q2EAT9P",
    "auth": true,
    "build_interval": 360,
    "build_type": "hybrid",
    "category_list": [
        {
            "type": "Movies",
            "name": "Films",
            "id": "RmbpYBrl2GV3pXB8o_ZmxiTCk6jH8uMXci"
        },
        {
            "type": "TV Shows",
            "name": "TV Series",
            "id": "root",
            "whitelist": ["q59pl7melx3qy3ikj2w38pxp2cpz5tkgfn9o9sxvyrv5hfk6yx"]
        },
    ],
    "client_id": "123456789012-gyj2sm7lwz28wthzlt8kuttlsntyajlh.apps.googleusercontent.com",
    "client_secret": "pDmb6Gsg2qPV-w5vpHxJBeKI",
    "cloudflare": "https://main.example.workers.dev",
    "kill_switch": false,
    "refresh_token": "1//vNlw3nF8DzRyIn7lVKbF1qucZ-wtUH38iLJEcwepW7iwPOZ138fPFg8nBqnFOTc4Ho-fmXIpKxtRMIlxvFsHR2oEgkN7LdclUYThF",
    "secret_key": "example",
    "signup": false,
    "tmdb_api_key": "mifx9yzruupc4749ib6muady24dj0621",
    "token_expiry": "2021-01-01 00:00:00.000000",
    "transcoded": false
}
```

# Variables glossary

- `access_token`: a secret authorization code given by Google, it expires in 1 hour (libDrive automatically generates a new one)
- `account_list`: a list of accounts formatted in JSON following this format:
```
[
    {
        "username": "USERNAME_1",
        "password": "PASSWORD_1",
        "pic": "PIC_URL_1",
        "auth": "AUTH_CODE_1"
    },
    {
        "username": "USERNAME_2",
        "password": "PASSWORD_2",
        "pic": "PIC_URL_2",
        "auth": "AUTH_CODE_2",
        "whitelist": ["root"]
    }
]

# username: any string
# password: any string
# pic: any image URL
# auth: randomly generated 50 characters [a-z][0-9]
# whitelist: an optional field which includes a list of folder IDs that a user can access. An empty list means the user cannot access anything
```
- `arcio`: **_OPTIONAL_** your [arc.io](https://arc.io) widget ID, set it to `dev` to support me!
- `auth`: a Boolean value of `true` or `false` which disables or enables need for logging in
- `build_interval`: the minimum time between automatic rebuilding of metadata (in minutes), `0` means never
- `build_type`: choose between `full` and `hybrid` (defaults to hybrid), full means the metadata is built for the entire structure of your folder, hybrid means only the root folder's metadata is built. Full mode takes longer to boot, but requests for each page are made faster.
- `category_list`: a list of Google Drive folders to be used by libDrive formatted in JSON following this format:
```
[
    {
        "type":"Movies",
        "name":"NAME_1",
        "id":"FOLDER_ID_1"
    },
    {
        "type":"TV Shows",
        "name":"NAME_2",
        "id":"FOLDER_ID_2",
        "whitelist": ["USER_1_AUTH_CODE", "USER_2_AUTH_CODE"]
    }
]

# type: any of these 3 options: Movies, TV Shows, Other
# name: any string
# id: the target Google Drive folder ID (you can also use the team drive ID, or 'root')
# whitelist: an optional field which includes a list of user auth IDs, the users in the list are the only people able to access the category. An empty list means no one can access the category
```
- `client_id`: secret token given by Google after creating a Google Developers console project credential
- `client_secret`: secret token given by Google after creating a Google Developers console project credential
- `cloudflare`: **_OPTIONAL_** a cloudflare worker URL used to mirror streams into cloudflare's lightning fast proxy
- `refresh_token`: secret authorization code given by Google, it never expires and is used to create a new `access_token`
- `secret_key`: a string with no special characters, it is used as a password to access the admin panel on libDrive
- `signup`: a Boolean value of `true` or `false` which disables or enables user sign up
- `tmdb_api_key`: secret token given by TMDB after creating a TMDB API account
- `transcoded`: enable or disable pre-transcoded Google Drive videos. With this enabled, video quality will be worse, but it will ensure ability to play almost all types of videos. Accepts boolean values `true` or `false`