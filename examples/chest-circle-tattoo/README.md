# Example: chest circle tattoo

A small mod made for this guide. It adds a ring on the chest to ECC's Body ink part, in four colours, for the female and the male body.

It shows chapter 2 of [the guide](../../docs/mod-file.md#2-add-a-new-part), a new part, and chapter 7, texts in two languages. It has no `.inkcharcustomization` file, no `.xl` file and no script.

![The chest circle in ECC's creator, with its colour row](../../images/chest-circle-creator.jpg)

## Try it

1. Install ECC 3.21.2 or later.
2. Copy the `archive` folder from [install](install) into your game folder.
3. Start the game, open the character creator and pick Body ink. The part has a new entry, Chest circle, with Off, Circle and four colours.

To take it out again, delete the two `ecc_example_chest_circle` files from `archive/pc/mod`.

## What is in the folder

| Where | What it is |
|---|---|
| `install/archive/pc/mod/ecc_example_chest_circle.archive` | The packed mod |
| `install/archive/pc/mod/ecc_example_chest_circle.ecc.json` | The ECC mod file. It has the name of the archive, so ECC knows they belong together |
| `source/archive` | The files of the archive, at the paths they have in it. Add them to a WolvenKit project to open them |
| `source/raw` | The pictures of the ring as PNG |

The archive holds these files, all in `ecc_example\chest_circle`:

| File | What it is |
|---|---|
| `pwa_chest_circle.app` | The appearance file for the female body. One appearance for each colour: `black`, `red`, `cyan`, `white` |
| `pwa_chest_circle.morphtarget`, `pwa_chest_circle.mesh` | Its mesh, a thin layer over the skin. The female body wears it through a morph file, as it wears the game's own tattoos |
| `pwa_chest_circle_fpp.app`, `pwa_chest_circle_fpp.mesh` | The same for the female body in first person |
| `pma_chest_circle.app`, `pma_chest_circle.mesh` | The same for the male body, which uses one mesh in both views |
| `pwa_chest_circle_d.xbm`, `pwa_chest_circle_fpp_d.xbm`, `pma_chest_circle_d.xbm` | The picture of each mesh: white, with the ring in the alpha channel |

## The mod file

```json
{
  "format": 2,
  "id": "ecc_example_chest_circle",
  "name": "ECC example: chest circle tattoo",
  "author": "Hvizeu",
  "version": "1.0.2",
  "needs": {
    "ecc": "3.21.1"
  },
```

The first lines are the same in every mod file. `id` is the name ECC saves characters with, so it never changes after a release. `needs` tells the player in the Mods tab when their ECC is too old.

```json
  "text": {
    "en-us": {
      "title": "Chest circle",
      "circle": "Circle",
      "black": "Black"
    },
    "pt-br": {
      "title": "C\u00edrculo no peito",
      "circle": "C\u00edrculo",
      "black": "Preto"
    }
  },
```

The texts of the mod, by language. A name that starts with `@`, such as `@title`, shows the text with that key in the player's language, or the `en-us` one. The other three colours are left out here.

```json
  "new": {
    "chest_circle_female": {
      "part": "bink",
      "name": "@title",
      "body": "female",
      "view": "torso",
      "choices": [
        {
          "id": "circle",
          "name": "@circle",
          "app": "ecc_example\\chest_circle\\pwa_chest_circle.app",
          "fpp": "ecc_example\\chest_circle\\pwa_chest_circle_fpp.app",
          "colors": [
            { "name": "@black", "color": "#0E0E12", "look": "black" },
            { "name": "@red", "color": "#B0161C", "look": "red" },
            { "name": "@cyan", "color": "#00BED6", "look": "cyan" },
            { "name": "@white", "color": "#ECECEC", "look": "white" }
          ]
        }
      ]
    },
```

- `new` has one entry for each new part. The key, `chest_circle_female`, never changes after a release.
- `part` is where it goes. `bink` is Body ink; the guide has the [list of part ids](../../docs/mod-file.md#part-ids).
- `body` is `female` here because the two bodies have different files. A second entry, `chest_circle_male`, does the same for the male body.
- `view` frames the pictures ECC takes of the part.
- `choices` lists what the player can pick, after Off. This mod has one, Circle.
- `app` is the appearance file. `fpp` is the one for first person. The male entry has no `fpp`, so the game uses `app` there too.
- `colors` gives the colour row. `color` is what the swatch shows, and `look` is the name of an appearance in the `.app`. Picking a colour puts that appearance on V.

That is the whole file. ECC builds the option, puts it in the game's list and takes its pictures.

## How the files were made

Every file is a copy of one of the game's own body tattoo files, with a few values changed.

1. The meshes are the game's `tx_000_pwa_base__full_tattoo_02`, `tx_000_pwa_fpp__full_tattoo_02` and `tx_000_pma_base__full_tattoo_02`, found under `base\characters\common\player_base_bodies`. The game has five of these, and each one has skin only where its own tattoo needs it. Number 02 covers the whole chest. The morph file is the game's too, pointed at the new mesh.
2. Each mesh got four materials on `base\materials\mesh_decal.mt`. All four use the same picture in `DiffuseTexture`. `DiffuseColor` is the ink: black, red, cyan or white. `DiffuseAlpha` is how strong the ink is on the skin.
3. Each mesh got four appearances with the names of the colours, one for each material.
4. The picture is white, and its alpha channel says where the ink goes. It has the layout of the body's skin texture. White lets `DiffuseColor` give the colour, so one picture is enough for every colour. At the middle of the chest the ring reaches the edge of its area in the picture, and there the ink runs a few pixels past the edge. Without that, a thin line of bare skin shows at the seam.
5. Each `.app` has one appearance for each colour, with one component: the mesh, or the morph file for the female body, with the matching `meshAppearance`. The components have names of their own, different from those of the game's tattoos.

## Make it your own

- For another design, paint it in white on the PNG files in `source/raw`, with the alpha channel as the shape, and import each one over its `.xbm` in WolvenKit. There are three pictures, one for each mesh. Use the body's skin texture as a guide for where things go.
- For another colour, add a material and an appearance to each mesh, an appearance to each `.app`, and a line to `colors` in both entries of the mod file.
- For a second tattoo, add a choice to `choices`, with its own `id`, `name` and looks.
- Before you release, move the files to a folder of your own, and give the mod file your own `id` and file name. Two mods with the same paths or the same `id` get in each other's way.

## Good to know

- A picture shows only where its mesh has skin and where that skin sits in the picture. The chest and the back are different places in it, so check your design in game.
- In these meshes the left and right halves of the chest use the same place in the picture, so a design there comes out mirrored.
- The meshes fit the game's own bodies. With a mod that changes the shape of the body, a mesh tattoo needs a version made for that body.
- ECC's own colour picker for tattoos works on the tattoos of the game's lists. A tattoo added as a new part brings its colours in `colors`, as this one does.
- New parts need a restart of the game after you install them or change the file.
