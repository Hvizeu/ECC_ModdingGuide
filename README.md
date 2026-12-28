# ECC Modding Guide

How to make your mod work with [Extended Character Creation](https://www.nexusmods.com/cyberpunk2077/mods/39232) (ECC), the character creator mod for Cyberpunk 2077.

You describe your mod in one small text file and ship it next to your archive. ECC reads the file and does the rest: it puts your options on the right body part, names them, shows their colours and takes their pictures. You do not change ECC, and most mods need no script.

It needs ECC 3.21.2 or later, on game 2.5 or 2.51.

## What you can do

| I want to | Read | Example |
|---|---|---|
| Put my option on a part, such as Neck, and give its colours | [Chapter 1](docs/mod-file.md#1-place-an-option-and-give-its-colours) | [1-place-and-colour](examples/1-place-and-colour.ecc.json) |
| Add new cyberware, a tattoo or another attachment | [Chapter 2](docs/mod-file.md#2-add-a-new-part) | [2-new-part](examples/2-new-part.ecc.json), [chest circle tattoo](examples/chest-circle-tattoo) |
| Add a new hair | [Chapter 3](docs/mod-file.md#3-add-a-new-hair) | [3-new-hair](examples/3-new-hair.ecc.json) |
| Add settings for my mod | [Chapter 4](docs/mod-file.md#4-add-settings) | [4-settings-and-menu](examples/4-settings-and-menu.ecc.json) |
| Open my own menu from ECC | [Chapter 5](docs/mod-file.md#5-add-your-own-menu) | [The script API](docs/api.md#mod-window-tab) |
| Say what my part hides on V | [Chapter 6](docs/mod-file.md#6-say-what-your-part-hides) | [5-languages-and-hides](examples/5-languages-and-hides.ecc.json) |
| Have my texts in several languages | [Chapter 7](docs/mod-file.md#7-texts-in-several-languages) | [5-languages-and-hides](examples/5-languages-and-hides.ecc.json) |
| Shape my own characters with ECC, or hear what the player does in the creator | [The script API](docs/api.md) | |

## Your first mod file

Say your mod is `my_mod.archive` and it already adds a neck option to the character creator.

1. Make a text file named `my_mod.ecc.json`.
2. Put this in it. `my_neck_slot` is the `uiSlot` of your option. Open your `.inkcharcustomization` file in WolvenKit to find it.

   ```json
   {
     "format": 2,
     "id": "my_mod",
     "name": "My mod",
     "author": "Me",
     "version": "1.0.0",
     "options": {
       "my_neck_slot": {
         "part": "neck",
         "name": "My neck"
       }
     }
   }
   ```

3. Ship both files in `archive/pc/mod`.
4. Start the game and open the character creator. Your option is on the Neck part, under the name you gave it.

The Mods tab of the creator lists your mod. When a line of your file is wrong, ECC leaves that line out and says under your mod what is wrong, so a mistake never breaks the creator.

ECC reads the file each time the creator opens. Change it, open the creator again, and you see the result. New parts and new hairs are the exception: they need a restart of the game.

## A whole mod to take apart

The [chest circle tattoo](examples/chest-circle-tattoo) is a small mod made for this guide: a ring on the chest, in four colours, for both bodies. The folder has the archive, the mod file, the source files and a page that explains each of them. Install it to see it in the creator, then change it into your own.
![The chest circle in ECC's creator, with its colour row](images/chest-circle-creator.jpg)

## What is in this repository

| Where | What it holds |
|---|---|
| [docs/mod-file.md](docs/mod-file.md) | The mod file: every chapter and every field |
| [docs/api.md](docs/api.md) | The script API, for mods with redscript or Cyber Engine Tweaks scripts |
| [examples](examples) | One mod file for each chapter, and the chest circle tattoo |
| [schema](schema/ecc-mod.schema.json) | A JSON schema. With it, editors such as Visual Studio Code mark mistakes while you type |

## Questions and problems

- A question about modding for ECC: ask on the [ECC Discord](https://discord.gg/GJTRrhw4aV).
- A bug in ECC: post it in the Bugs tab of the [Nexus page](https://www.nexusmods.com/cyberpunk2077/mods/39232), with your logs.

The examples are there to be copied. Use them in your own mods.

Copyright (c) 2026 Henrique Vizeu (Hvizeu).
