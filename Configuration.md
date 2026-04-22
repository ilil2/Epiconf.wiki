# Epiconf configuration

## Configuration file

In epiconf you can configurate your epita's configuration
To open the configuration file, type `config` in your shell

The configuration file is a ini file
So it work like this:
```ini
[Category]
variable=value
```

## Default configuration

The default configuration file is:
```ini
[General]
MOD=Mod4                ; Keycaps for I3 (Mod4 = Win, Mod1 = Alt)
EPICONF_ASCII=enable    ; Write EPICONF in the top of shell
INACTIVITY_TIME=60      ; Time before auto i3lock (in second)

[Wallpaper]
WALLPAPER_TIME=300      ; Time before change wallpaper (in second)

[Game]
GAMES=disable           ; Activate games commands (lunar, osu)

[Music]
MUSIC_LOADER=enable     ; Install Spotify and Deezer
MUSIC=spotify           ; Main music app (spotify, deezer)

; You can choose which module go on left, right or center
[Polybar_left]
xworkspaces=enable      ; Show active and used workspaces

[Polybar_right]
afssize=enable          ; Show the afs size
memory=enable           ; Show the RAM utilisation
cpu=enable              ; Show the CPU utilisation
date=enable             ; Show the date and hour

[Vim]
MOUSE=disable		        ; Mouse on vim
INSERT_AT_START=disable ; Insert mode at start
CLOSE_BRACKET=enable	; Close (, [, ', ", {
SNIPPETS=enable		        ; Activate snippets with @
```

## Fields

Here is the details of each fields.

- `General`
  - `MOD` : `$mod` key for i3. Can be `Mod4` for `Win` or `Mod1` for `Alt`
  - `EPICONF_ASCII` : On enable, `EPICONF` ascii art will be print on each shell
  - `INACTIVITY_TIME` : Time (in second) of inactivity time before auto-i3lock
- `Wallpaper`
  - `WALLPAPER_TIME` : Time (in second) before your wallpaper change
- `Game`
  - `GAMES` : On enable, games commands are enabled
- `Music`
  - `MUSIC_LOADER` : Install Spotify and Deezer on startup
  - `MUSIC` : The music player you use
- `Vim`
  - `MOUSE` : Enable mouse in vim
  - `INSERT_AT_START` : Start vim in insert mode
  - `CLOSE_BRACKET` : Enable auto-closing brackets and quotes
  - `SNIPPETS` : Enable epiconfs snippets for vim

Polybar configuration is different, you can have `Polybar_left` or `Polybar_right` and put inside modules:
- `xworkspaces` : For workspaces
- `afssiwe` : To see your afs size
- `memory` : For RAM
- `cpu` : For CPU
- `date`: For date and hour