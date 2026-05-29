# Shell

The Epiconf shell is bash with a custom configuration

## Aliases

### Archi

- `gtg` : Create a `.gitignore` with basic ignored files
- `ath` : Create a `AUTHORS` with you inside
- `rdm` : Create a `README` with an `Hello World!` inside
- `mkarchi` : Execute `gtg`, `ath` and `rdm`
- `cdclone` : Clone and go inside
- `carchi` : Make archi for C "piscine"
- `mksh` : Create shell with `chmod +x` and open vim

### C

- `gcw` : Run `gcc =` with `-std=c99 -pedantic -Werror -Wall -Wextra -Wvla` flags
- `cf` : Similar to `clang format -i`
- `cfe` : Similar to `clang-format-epita` (with C clang-format)
- `lc` : Create a coverage with all given sources files (in C)

### Epiconf

- `epiconf` : Show Epiconf help
- `update-conf` : Update Epiconf
- `reset-conf` : Reset to EPITA's config
- `config` : Open Epiconf config file 

### Games

- `lunar` : Launch Minecraft
- `osu` : Launch Osu
- `doom` : Launch Doom

### Git

- `add` : Similar to `git add` and `git status`
- `push` : similar to `git commit` and `git push`

### Pkgs

- `nix-clear` : Remove unused nix packages
- `bluetooth` : Start bluetooth manager
- `run-polybar` : Start new status bar
- `spotify` : Start spotify
- `deezer` : Start deezer

### Troll

- `rickroll` : Do a rickroll
- `movie` : Start movie (ascii theater) and i3lock

### Your aliases

You can create your aliases in `~/bash/user.sh`