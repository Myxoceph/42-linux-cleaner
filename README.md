# mclean

A one-file Bash script that frees disk space on the **42 Linux workstations** by clearing application caches. The machines run most desktop apps as Flatpaks with a small home quota, so caches fill it up fast; `mclean` clears them in a few seconds and tells you how much space it recovered.

## What it cleans

| Application | What is removed |
|---|---|
| Google Chrome (Flatpak) | cache, component and extension caches, Service Worker caches, File System storage (all profiles) |
| Brave (Flatpak) | cache, shader caches, media cache, crash reports, debug log, **and browsing History, Top Sites and Favicons** |
| VS Code | caches, cached data and downloaded extension packages |
| Discord, Spotify, Firefox (Flatpak) | caches |
| npm, Bun | package caches (`~/.npm/_cacache`, `~/.bun/install/cache`) |
| Every Flatpak app | `~/.var/app/*/cache` |
| System | `~/.cache` and the Trash (`~/.local/share/Trash`) |

> **Note:** for Brave it also deletes your browsing history and the new-tab "Top Sites". Remove those lines from `cache_directories` in `mclean.sh` if you want to keep them.

The script asks for confirmation before deleting anything (`Y/n`), then prints each folder it cleaned and the total space saved.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/Myxoceph/42-linux-cleaner/main/mclean.sh -o ~/mclean.sh
chmod +x ~/mclean.sh
echo 'alias mclean="$HOME/mclean.sh"' >> ~/.zshrc     # or ~/.bashrc
```

Open a new terminal (or `source` the file you edited), then run:

```bash
mclean
```

## Customising

All paths are in the `cache_directories` array at the top of `mclean.sh`. Add or remove entries to choose what gets cleaned; only paths that exist are touched.
