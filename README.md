# Switch Sports mods

Mods for Nintendo Switch Sports 1.5.0 that work with [ELSA - Modloader](https://github.com/JediSolar1/elsa-modloader). The Store tab in the game shows what is in this repository.

To install a mod by hand, copy its folder from `mods/` to `sd:/elsa/mods/` and restart the game. Offline play only.

## Add a mod

1. Make it with the packer of ELSA and put the folder in `mods/`. The folder name is the id of the mod: small letters, numbers, `.` and `-`.
2. Run `python -I tools/make_store.py FOLDER_OF_THIS_REPOSITORY` from ELSA. It writes `store.ini`, the list that the game reads.

Do not upload files, models or textures taken from the game.
