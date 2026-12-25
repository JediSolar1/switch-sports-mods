# Switch Sports mods

Mods for Nintendo Switch Sports 1.5.0 that work with [ELSA - Modloader](https://github.com/JediSolar1/elsa-modloader). The Store tab in the game shows what is in this repository.

To install a mod by hand, copy its folder from `mods/` to `sd:/elsa/mods/` and restart the game. Offline play only.

**Map Selector** adds the choice of the tennis court to Match Settings: Hard, Clay, Grass or Random. Other mods can add courts: [ELSA, Add a court](https://github.com/JediSolar1/elsa-modloader/blob/main/docs/ADD-A-COURT.md). It needs ELSA 0.2.0 or later.

**Test Controls** is for people who make mods: a Pro Controller counts as a pair of Joy-Con, and a PC or an AI can play. How to use it: [ELSA, Play from a PC](https://github.com/JediSolar1/elsa-modloader#play-from-a-pc-for-testing). It needs ELSA 0.1.3 or later.

**Hats, Glasses and Masks for Miis** needs ELSA 0.2.0 or later. An older ELSA shows "Failed". It holds only calculated sizes and positions, no files of the game.

**Tiny Ball** needs ELSA 0.2.0 or later. Choose it under Customize > Custom Items > Tennis Balls. With ELSA 0.2.0 the game draws its grey disc around the flying ball, ELSA 0.3.0 hides it.

**Fireball** needs ELSA 0.2.0 or later. Choose it in the same place.

**Super Speed Tennis** needs ELSA 0.3.0 or later. Press X in the Match Settings of tennis. It starts switched to Off.

**CPU Miis** needs ELSA 0.3.0 or later. Press Y in the Match Settings of tennis. Your Miis are only read, never changed.

**Ned Antlers** needs ELSA 0.3.0 or later. Choose them under Customize > Custom Items > Tennis Rackets.

ELSA 0.2.0 shows "Failed" for the three mods that need 0.3.0. Update ELSA first: its card is in the Store tab too.

## Add a mod

1. Make it with the packer of ELSA and put the folder in `mods/`. The folder name is the id of the mod: small letters, numbers, `.` and `-`.
2. Run `python -I tools/make_store.py FOLDER_OF_THIS_REPOSITORY` from ELSA. It writes `store.ini`, the list that the game reads.

Mods of this repository are published under the name `JediSolar1` (`author = JediSolar1`, id `jedisolar1.name-of-the-mod`).

Test every outfit with a Mii, and look at the player icon and the character again after a restart of the game. If the game shows its default girl instead, the saved Mii data was damaged. ELSA 0.1.0 did that, so use 0.1.1 or later, and choose the Mii once more under Customize > Body. A mod with a code patch must follow [this guide](https://github.com/JediSolar1/sports-decomp/blob/main/modding/OUTFITS.md#saving-a-look-without-damaging-the-mii).

Do not upload files, models or textures taken from the game.
