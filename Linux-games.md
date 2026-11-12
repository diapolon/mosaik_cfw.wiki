Mosaik can start native games built for the console (64-bit ARM Linux). Not all of them will work: it depends on how the game was prepared.

## Adding a game

Create a folder in `Arcade/Linux` with the game and a `launch.sh` file that starts it:

```
Arcade/Linux/MyGame/
    launch.sh      required: starts the game
    game.json      optional: title and options
    cover.png      optional: cover
```

## The game.json file

```
{
  "title": "My game",
  "year": "2024",
  "author": "Author",
  "env": { "VARIABLE_NAME": "value" },
  "keys": { "A": "SPACE", "START": "ENTER" }
}
```

| Option | Description |
|---|---|
| `title`, `year`, `author` | Shown in the library and on the game's details page. |
| `env` | Environment variables set before the game starts. |
| `keys` | For games that don't read controllers: each console button presses the given keyboard key. |

## During the game

Hold **Menu** for 1 second for the menu with resume, volume, brightness and exit. Sleep with the power button works here too.

## Apps

Programs that aren't games (tools, players, viewers) go in `Arcade/Apps`, one folder per app, prepared like a Linux game:

```
Arcade/Apps/MyApp/
    launch.sh      required: starts the app
    app.json       optional: title, description, author, env, keys
    icon.png       optional: icon
```

When there is at least one app, the home screen gets an **Apps** entry with the list. Apps start like Linux games (hold **Menu** to quit) and don't go into the library, recent games or play time. You can copy them with Transfer files; they go into the backup with the games, and Erase everything removes them.

## If something goes wrong

With the diagnostic log on, what the game prints goes to `Arcade/Logs/linux-games.log`.
