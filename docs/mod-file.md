# The ECC mod file

For mod authors. It needs ECC 3.21.1 or later, on game 2.5 or 2.51.

You describe your mod in one small text file and ship it next to your archive. ECC reads it and does the rest. You do not change ECC, and most mods need no script.

| I want to | Go to |
|---|---|
| Put my option on a part, such as Neck, and give its colours | [1](#1-place-an-option-and-give-its-colours) |
| Add new cyberware, a tattoo or another attachment | [2](#2-add-a-new-part) |
| Add a new hair | [3](#3-add-a-new-hair) |
| Add settings | [4](#4-add-settings) |
| Open my own menu from ECC | [5](#5-add-your-own-menu) |
| Say what my part hides on V | [6](#6-say-what-your-part-hides) |
| Have my texts in several languages | [7](#7-texts-in-several-languages) |

Each chapter has an example in [examples](../examples). Copy the one you need and change it.

## The file

If your archive is `my_mod.archive`, name the file `my_mod.ecc.json` and put both in `archive/pc/mod`. That is how ECC knows they belong together. When your mod has more archives, name them: `"archives": ["my_mod_a.archive", "my_mod_b.archive"]`.

Every file starts with these lines:

| Line | What it is |
|---|---|
| `"format": 2` | The form of the file. Always 2 |
| `"id": "my_mod"` | A short name for ECC: letters, digits and `_`. Never change it after a release: settings and characters are saved with it |
| `"name"`, `"author"`, `"version"` | What the Mods tab shows |
| `"needs"` | What your mod cannot work without: `"mods": ["ArchiveXL"]`, and `"ecc": "3.21.1"` for the lowest ECC. The Mods tab tells the player what is missing |

ECC reads the file each time the character creator opens. Change it, open the creator again, and you see the result. New parts and new hairs are the exception: they need a restart of the game.

A mistake never breaks the creator. ECC leaves out the wrong line, and the Mods tab says under your mod what is wrong. The ECCNative log in `red4ext/logs` has the same lines.

For help while you type, add `"$schema": "ecc-mod.schema.json"` as the first line and keep [ecc-mod.schema.json](../schema/ecc-mod.schema.json) in the same folder on your PC. Editors such as Visual Studio Code then mark mistakes.

## 1. Place an option and give its colours

For a mod that already adds an option to the character creator.

```json
{
  "format": 2,
  "id": "my_neck_mod",
  "name": "My neck mod",
  "author": "Me",
  "version": "1.0.0",
  "needs": {
    "mods": [
      "ArchiveXL"
    ]
  },
  "options": {
    "my_neck_slot": {
      "part": "neck",
      "name": "My neck",
      "colors": {
        "red": "#CC0000",
        "gold": "#D4AF37",
        "pink glow": {
          "color": "#F79CFE",
          "glow": "#FF0066",
          "name": "Hot pink"
        }
      }
    }
  }
}
```

- The key, here `my_neck_slot`, is the `uiSlot` of your option. Open your `.inkcharcustomization` file in WolvenKit to find it.
- `part` is one id from the table below.
- You can leave `part` out for an option of one side: when the internal name of your option holds left or right and an eye, ear, arm, hand, leg or foot, for example `me__cyberware_arm_left`, ECC puts it on that part by itself. A file always wins.
- Two colour options for the left and the right eye behind one switch, with the game's `eyes_color` on the switch's other value, become the tabs Left eye and Right eye. The switch itself is not shown: ECC turns it when the player picks a colour.
- `name` is the name on the tab. `order` sorts your options on one part, the lowest first.
- `colors` gives each value its colour as a hex code. The key is the name of the value in your option. `glow` paints the second half of the swatch, and `name` changes the label. Give every value a colour: if one has none, the whole row shows names in place of swatches.
- `view` frames the picture another way: `head`, `torso`, `hand`, `back`, `neck`, `arm`, `waist`, `legs` or `feet`.

Leave `colors` out when your values already have their colours in the option file, or colour words in their names (see [Colours from names](#colours-from-names)). Hairs take no colours here: they use the game's own.

### Part ids

| Id | Part | Id | Part |
|---|---|---|---|
| `brows` | Brows | `head` | Head |
| `eyes` | Eyes | `neck` | Neck |
| `nose` | Nose | `shoulders` | Shoulders |
| `ears` | Ears | `arms` | Arms |
| `cheeks` | Cheeks | `chest` | Chest |
| `mouth` | Mouth | `back` | Back |
| `jaw` | Jaw | `waist` | Waist |
| `skin` | Skin | `hips` | Hips |
| `hair` | Hair | `hands` | Hands |
| `beard` | Beard (male body only) | `intim` | Intimate |
| `makeup` | Makeup | `legs` | Legs |
| `ink` | Face ink | `feet` | Feet |
| `pierce` | Piercings | `bink` | Body ink |
| `cyber` | Cyberware | `bscar` | Scars (body) |

Voice and Clothing take no options.

## 2. Add a new part

For a mesh of your own. You pack the mesh and an appearance file (`.app`) in an archive. You do not make an `.inkcharcustomization` file.

```json
{
  "format": 2,
  "id": "my_new_neck",
  "name": "My new neck",
  "author": "Me",
  "version": "1.0.0",
  "new": {
    "neck": {
      "part": "neck",
      "name": "My neck",
      "body": "female",
      "choices": [
        {
          "name": "Slim",
          "app": "my_mod\\neck.app",
          "colors": [
            {
              "name": "Red",
              "color": "#CC0000",
              "look": "slim_red"
            },
            {
              "name": "Blue",
              "color": "#0033CC",
              "glow": "#66CCFF",
              "look": "slim_blue"
            }
          ]
        },
        {
          "name": "Heavy",
          "app": "my_mod\\neck.app",
          "look": "heavy"
        }
      ]
    }
  }
}
```

- `new` holds one entry for each part. Its key, here `neck`, must not change after a release.
- `body` is `female`, `male` or `both`. Make two entries when the bodies have different files.
- Each choice names an `app` and the `look`: the name of an appearance in that file. With `colors`, each colour has its own look.
- A choice may have an `id`. Without one ECC makes it from the name, so a renamed choice counts as a new one. Give an `id` if you may rename it later.
- `fpp` on a choice is a second appearance file for first person, for a part the player sees on their own body. Its looks have the same names. Without it a body part uses `app` in first person too, and a face or neck part does not show there.
- `view` frames the pictures, as in chapter 1.
- ECC adds Off as the first choice.
- A mesh alone is not enough. The game always loads an appearance file.
- The part exists only while ECC is installed.

## 3. Add a new hair

```json
{
  "format": 2,
  "id": "my_new_hair",
  "name": "My new hair",
  "author": "Me",
  "version": "1.0.0",
  "new": {
    "long_hair": {
      "part": "hair",
      "name": "My long hair",
      "body": "female",
      "app": "my_mod\\long_hair.app"
    }
  }
}
```

- The `.app` needs one appearance for each hair colour of the game, with the game's names, such as `05_brown_liquorice`. Copy a hair `.app` of the game and change its mesh.
- `cyberware` is the version of the hair for a head with cyberware. Without it ECC uses `app`.
- `fpp` is the version for first person. Without it the hair does not show there.
- For extra hair colours from other mods, add the hair to ArchiveXL's scopes `player_wa_hair.app` and `player_wa_hair.mesh` in an `.xl` file, as other hair mods do.

## 4. Add settings

For a mod with scripts. Your mod gets its own tab in ECC's Settings.

```json
{
  "format": 2,
  "id": "my_script_mod",
  "name": "My script mod",
  "author": "Me",
  "version": "1.0.0",
  "needs": {
    "ecc": "3.21.1"
  },
  "settings": [
    {
      "id": "glow",
      "type": "toggle",
      "name": "Glow",
      "note": "Lights up at night.",
      "default": true
    },
    {
      "id": "style",
      "type": "choice",
      "name": "Style",
      "choices": [
        "Clean",
        "Worn",
        "Broken"
      ],
      "default": 0
    },
    {
      "id": "strength",
      "type": "slider",
      "name": "Strength",
      "min": 0,
      "max": 100,
      "step": 5,
      "default": 50
    },
    {
      "id": "reset",
      "type": "button",
      "name": "Reset"
    }
  ]
}
```

ECC draws the settings, keeps what the player picks and gives it to your script:

```swift
@if(ModuleExists("ECC.Api.V3"))
import ECC.Api.*

@if(ModuleExists("ECC.Api.V3"))
public func MyModGlows() -> Bool {
  return ECCApi.ModSettingBool(n"my_script_mod", n"glow", true);
}
```

To hear about a change at once, listen for the event `ECC/ModSetting`. A button only sends the event. See [api.md](api.md).

## 5. Add your own menu

Register a tab with `ECCApi.RegisterModTab` and give it the `id` of your file. Your row in the Mods tab then has a Menu button that opens it. [api.md](api.md) has the code to copy. A menu without a file works too and gets a row of its own.

## 6. Say what your part hides

ECC takes the pictures of your part on a stand-in for V. If your part replaces an arm or cuts the skin, say so, or the old arm shows through.

```json
{
  "format": 2,
  "id": "my_arm_mod",
  "name": "My arm mod",
  "author": "Me",
  "version": "1.0.0",
  "text": {
    "en-us": {
      "arm": "Steel arm",
      "red": "Red"
    },
    "pt-br": {
      "arm": "Bra\u00e7o de a\u00e7o",
      "red": "Vermelho"
    }
  },
  "options": {
    "my_arm_slot": {
      "part": "arms",
      "name": "@arm",
      "view": "arm",
      "colors": {
        "red": {
          "color": "#CC0000",
          "name": "@red"
        }
      }
    }
  },
  "hides": [
    {
      "part": "my_steel_arm",
      "hide": [
        "a0_000_pwa_base__nails_l"
      ],
      "chunks": [
        {
          "part": "a0_001_pwa_base_hq__full",
          "chunks": [
            0
          ]
        }
      ]
    }
  ]
}
```

- `part` is the name of a component in your `.app`.
- `hide` lists the components of V that go away.
- `chunks` lists the pieces of a component that go away, counted from 0.
- `skin` is `body` or `face` when your part takes V's skin tone.

This changes only the pictures. V in the game looks the way your mod makes her.

## 7. Texts in several languages

Put your texts under `text`, by language, as in the example above. Write `@arm` where a name goes, and ECC shows the text named `arm` in the player's language, or the `en-us` one. The languages are those of the game, such as `pt-br`, `de-de` or `jp-jp`. A `LocKey#` number of your own works as well.

ECC's own view shows a new part or hair in the player's language. The game's own creator, ECC's Classic view, shows the `en-us` text, unless you use a `LocKey#` number.

## Sub-options

A main setting that is a switcher names its sub-options in its `uiSlots`, and each of its values lists the option names it turns on. ECC shows those sub-options on the same page as the main setting. They need no line in the file.

| Sub-option | How ECC shows it |
|---|---|
| One value | Not shown |
| Values with different colours, or with icons | A colour row |
| Up to 6 named values, such as Enabled and Disabled | Style buttons |
| More named values | A colour row with their names |
| A second sub-option of the same kind | A tab of its own on the same part |

## Colours from names

A mod often has one long list with every model in every colour. ECC can read such a list from the names of its values and show it as models, with the colours and the effects below them.

End each name with the colour, and then the effect if there is one: `neck_1_black_gold_pulsing` is model `neck_1`, black and gold, pulsing.

| Part of the name | Words ECC knows |
|---|---|
| Colour, one or two | red, yellow, green, orange, blue, pink, purple, violet, magenta, cyan, teal, white, black, grey, gray, silver, chrome, gold, bronze, copper, brown; each also with dark or light, such as `bluedark` or `dark blue` |
| Effect | none, glow, glowing, emissive, neon, pulsing, scrolling, blinking, animated |

- ECC reads the `localizedName` of a value, or its internal name when it has none.
- Every value needs a colour in its name and no two may read the same. If one does not fit, the list stays as it is. A value without a name turns the part off.
- A sub-option with such names becomes a colour row with effect buttons. If you set real colours on the values, ECC uses those.

## Pictures

Each value gets a picture that ECC takes of the part itself, not the icon of your mod. If your main setting leads a `link` group, the linked parts are in the picture too. The picture is framed on the part you chose. To frame it another way, use `view`.

## What the Mods tab says

| Text | What to do |
|---|---|
| Changes the same files as ... | Two mods replace one file and only one of them shows. Rename your files or tell players to pick one |
| A file is missing: ... | The mod names a file that no archive holds. Pack it, or tell players to install the mod again |
| The mod file is damaged. Install the mod again. | A file of the mod cannot be read |
| Needs ArchiveXL | The mod has an `.xl` file and ArchiveXL is not installed |
| For female V, For male V | The mod has files for one body only. This is a note, not a problem |
| Needs ... | Your file says the mod needs this, and it is not installed |
| Could not be added to the game. Restart the game. | A new part or hair was added while the game was running |
| Not set up for ECC yet | Add a mod file, or add the option to yours |
| Unknown part: ... | Use an id from the part table |
| ...: not on this body | The part is not on this body, such as Beard on a female body |
| ... takes no options | Voice and Clothing take none; pick another part |
| ... cannot be read | The file is not valid JSON or does not follow the form above. The ECCNative log in `red4ext/logs` says why |
| ... needs a newer ECC | The `format` number is higher than this ECC reads |

## Good to know

- If two files name the same `uiSlot`, the first file name in the alphabet wins.
- A file cannot move an option of the game or one ECC already lists, such as `hairstyle`.
- ECC's own colours for tattoos reach the tattoos of the game's Face ink and Body ink lists, also when a mod adds to those lists or replaces their pictures. A tattoo you add as a new part brings its own colours in `colors`.
- A preset remembers which mods it uses. A player without your mod sees its name on the preset.
- Limits: 256 KB a file, 512 options, 128 colours an option, 64 new parts or hairs, 64 choices each, 24 settings.
