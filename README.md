# Rush Mode for Tactics Ogre: Reborn

Version 2026.12.26.3. Unofficial and free.

A run through random battles, played inside the game with its own screens, sounds and rules. You begin with one random unit, and up to twelve of your units fight in a battle later on.

- **Choose your battles.** Three to pick from after every victory, on 244 of the game's maps, each with three bonus objectives.
- **Choose your rewards.** One of three cards: a unit, equipment, a spell, items or gold. Beaten leaders can join you.
- **Hundreds of units to roll**, from ordinary soldiers to named characters, in four tiers.
- **Deneb's Emporium** sells covered cards.
- **Palace of the Dead** offers 80 challenges for the next battle, with prizes to match.
- **Chaos Gate** gives and merges traits, up to three for each unit.
- **Rivals of Valeria** appear in battles, remember you and come back.
- **Rush** is the casual run with normal saves. **Iron Mode** keeps one save, has no Retreat in battle, and a lost battle ends the run.
- You can leave the party formation again in both modes. That does not count as a retreat.
- **Auto Battle** is there from the first battle of a run.
- **Rush Options** on the title menu: rivals, throwing units, enemy AI, downhill archers, upgraded generics, a Nightmare in every Palace hand, a Legendary start, unlimited battle rolls.

Also included: **five-speed fast forward** (the game's speed button, F3 normal, F4 5x) and the **Retro Sprite Mod** (F5 sprites, F6 terrain). The game starts with the Reborn sprites.

## Install

For the Steam version 1.0.8 on Windows. Nothing else is needed.

1. Close the game.
2. In Steam, right-click **Tactics Ogre: Reborn → Manage → Browse local files**.
3. Extract the ZIP into that folder, so that `dinput8.dll` is beside `Tactics Ogre Reborn.exe`.
4. Start the game from Steam. **Rush** and **Iron Mode** are on the title menu.

Only one mod can use `dinput8.dll`. If Windows asks whether to replace it, another mod is already there. If you use the [TO:R Editor](https://github.com/ztousignant88/tor-reborn-editor), do not install this ZIP: its files would replace the editor's and switch your other mods off. The editor has Rush Mode itself since version 2026.12.26, under Integrated Mods → Rush Mode.

To remove it, delete `dinput8.dll`, `menu-mods.ini` and `rush-mode.dat`. No game file is changed. Runs have their own save files, whose names begin with `RUSH` or `IRON`; your story saves are not touched.

The mod contains no pictures, sprites, music, voices or texts of the game. They are read from your own copy while you play. Rush Mode's own screens are in English.

## Source

`source` holds everything the DLL is built from. With Python 3.10+ and [Zig 0.15.2](https://ziglang.org/download/) on Windows:

```powershell
python source/loader-source/build.py --profile steam --zig "C:\Tools\zig\zig.exe"
```

The result is `source/loader-source/build/steam-1.0.8.dll`; in the game folder it is called `dinput8.dll`. No game files are needed for the build. The same loader is part of the [TO:R Editor](https://github.com/ztousignant88/tor-reborn-editor), so its other modules are in there too, switched off.

Free software under the GNU General Public License, version 3. Tactics Ogre: Reborn belongs to Square Enix; this mod has no connection with them.
