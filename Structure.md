# Movies structure

## File naming

libDrive can recognize the following naming types:

- Iron.Man.2008.1080p.WEBRip.DDP5.1.Atmos.x264.mkv
- (2008) Iron Man.mkv
- Iron Man (2008).mkv
- Iron Man.mkv _(not recommended)_

Other naming will probably not be recognized, but will still be accessible by libDrive without any metadata (no posters, movie info etc.)

## Folder structure

The movie files can be anywhere in the root directory, they can be in subfolders, or sub-subfolders. There is no wrong structure for movie files, but certain structures will make scanning faster (the less subfolders the better)

Correct ✔

```
- ROOT_DIRECTORY
  - MOVIE_1.mp4
  - MOVIE_2.mp4
  - MOVIE_3.mp4
  - MOVIE_4.mp4
```

Correct ✔ (but not recommended for faster scanning)

```
- ROOT_DIRECTORY
  - MOVIE_1.mp4
  - SUB_FOLDER_1
    - MOVIE_2.mp4
  - SUB_FOLDER_2
    - SUB_SUB_FOLDER_1
      - MOVIE_3.mp4
      - MOVIE_4.mp4
```


# TV shows structure

## File naming

libDrive can recognize the following naming types:

- The.Mandalorian.2019
- (2019) The Mandalorian
- The Mandalorian (2019)
- The Mandalorian _(not recommended)_

Other naming will probably not be recognized, but will still be accessible by libDrive without any metadata (no posters, show info etc.)

## Folder structure

All the TV shows' folders must be in the root directory, followed by each season of the TV show, followed by each episode

Correct ✔

```
- ROOT_DIRECTORY
  - SHOW_1
    - SEASON_1
      - EPISODE_1.mp4
      - EPISODE_2.mp4
      - EPISODE_3.mp4
    - SEASON_2
      - EPISODE_1.mp4
      - EPISODE_2.mp4
      - EPISODE_3.mp4
  - SHOW_2
    - SEASON_1
      - EPISODE_1.mp4
      - EPISODE_2.mp4
      - EPISODE_3.mp4
    - SEASON_2
      - EPISODE_1.mp4
      - EPISODE_2.mp4
      - EPISODE_3.mp4
```

Incorrect ❌

```
- ROOT_DIRECTORY
  - SUBFOLDER_1
    - SHOW_1
      - SEASON_1
        - EPISODE_1.mp4
        - EPISODE_2.mp4
        - EPISODE_3.mp4
      - SEASON_2
        - EPISODE_1.mp4
        - EPISODE_2.mp4
        - EPISODE_3.mp4
    - SHOW_2
      - SEASON_1
        - EPISODE_1.mp4
        - EPISODE_2.mp4
        - EPISODE_3.mp4
      - SEASON_2
        - EPISODE_1.mp4
        - EPISODE_2.mp4
        - EPISODE_3.mp4
```