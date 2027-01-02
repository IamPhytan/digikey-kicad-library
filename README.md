# DigiKey KiCad library, corrected by Handmade Electronics

A KiCad 10 library of 1,073 parts. Each symbol is linked to one footprint and has an orderable part number.

**Our goal is accurate footprints.** When you use a part from this library, its footprint should match the manufacturer's specification. We are not trying to list everything DigiKey sells.

> This is an independent, corrected copy of [DigiKey's original library](https://github.com/Digi-Key/digikey-kicad-library), which DigiKey describes as unmaintained. **It is not an official DigiKey release.**

**[Download the latest version](https://github.com/Handmade-Electronics/digikey-kicad-library/releases/latest)** · **[See what changed](CHANGELOG.md)** · **[What the words mean](DEFINITIONS.md)**

## What the version name means

```
v2.2.1-HE.1
 │ │ │  │ └─ Release: goes up if we have to fix this same version
 │ │ │  └─── HE: Handmade Electronics
 │ │ └────── Small fix: a few small corrections
 │ └──────── Update: new checks, new footprints or many corrections
 └────────── Major: a large change, such as needing a newer KiCad
```

So v2.2.1-HE.1 is the first small fix to the second update of version 2, and our first release of it.

Read the [change log](CHANGELOG.md) before you update, whichever number went up.

## What we corrected

We compared the footprints with the manufacturers' datasheets and drawings, and fixed the ones that were wrong. The [change log](CHANGELOG.md) lists every part we changed, why, and which document we used. Where the pads changed, a picture shows the old pads in red and the new pads in green.

We also added missing vias, and areas to keep free of copper.

Many connectors and radio modules also show where the edge of your board goes. Radio modules with a built-in antenna show where to keep copper away, if the manufacturer gives that information.

## Who does the work

Claude, an AI assistant, does most of the measuring, comparing and editing. The owner of Handmade Electronics directs the work, personally inspects every change, and approves it before it is published. Nothing is uploaded without that approval.

## Before you order a board

- **Check the footprint against the part's datasheet.** Our corrections come from documents. We have not test-fitted the parts.
- **Check that the part is still sold.** Status labels such as Active may be out of date.
- **Look at the parts we could not fully check:** DS2413P+, MAX31865ATP+ and E8199-001-01. For 30 more footprints we had no usable manufacturer's drawing. They are listed in the [change log](CHANGELOG.md), under "Not checked" in v2.2.0-HE.1.
- **Set the smallest hole to 0.2 mm.** Many footprints have vias with 0.2 mm holes under the chip. In KiCad, go to *File → Board Setup → Design Rules → Constraints*.
- **Ask your board manufacturer about the vias.** Check that they can drill 0.2 mm holes. Ask them to fill or cover the vias under solder paste.

## Install

You need **KiCad 10**. Older versions cannot open these footprints.

1. Open the [latest release](https://github.com/Handmade-Electronics/digikey-kicad-library/releases/latest) and download **Source code (zip)**. Unzip it somewhere permanent, because KiCad reads the files from there.
2. In KiCad, choose **Preferences → Manage Symbol Libraries**. On the **Global Libraries** tab, click the folder button. Open the `digikey-symbols` folder and select all the `.kicad_sym` files.
3. Choose **Preferences → Manage Footprint Libraries**. On the **Global Libraries** tab, click the folder button and select the `digikey-footprints.pretty` folder.
4. Check that the footprint library's nickname is exactly `digikey-footprints`. The symbols use this name to find their footprints.

Every footprint has a 3D model stored inside it, so the 3D viewer needs no extra setup. Just under half of the models are KiCad's own. Most of the others were drawn for this library from the manufacturers' drawings, and they are simplified.

### Update from an older copy

Finished designs keep their own copies of the old symbols and footprints. Read the top of the [change log](CHANGELOG.md) before you update one. **Update the symbol and footprint together**, because some parts have new pin numbers or a new footprint.

### Older versions of KiCad

Damien LaRocque keeps versions for KiCad [6](https://github.com/IamPhytan/digikey-kicad-library/tree/v6), [7](https://github.com/IamPhytan/digikey-kicad-library/tree/v7), [8](https://github.com/IamPhytan/digikey-kicad-library/tree/v8) and [9](https://github.com/IamPhytan/digikey-kicad-library/tree/v9). They do not include the corrections made here.

## What is in the library

| Folder | Contents |
|---|---|
| `digikey-symbols` | Symbols, grouped by DigiKey's part families |
| `digikey-footprints.pretty` | Footprints |
| `pad-changes` | Pictures of the pads we changed |
| `src` | The same symbols, with one part in each file |

Each symbol also has:

- the DigiKey part number
- the manufacturer and its part number
- the category, family and a short description
- links to the datasheet and DigiKey's product page
- the part status

DigiKey took this information from [digikey.com](https://www.digikey.com) when it made the library. It may be out of date.

### Name endings

| Ending | Meaning |
|---|---|
| `_Obsolete` | No longer made |
| `_NRND` | Not recommended for new designs |
| `_LTB` | Last time buy: the manufacturer has set a final order date |
| `_NonStock` | DigiKey did not keep it in stock when the library was made |

## Report a mistake

If a footprint or symbol looks wrong, [open an issue](https://github.com/Handmade-Electronics/digikey-kicad-library/issues/new). You need a free GitHub account. Please include:

- the part number
- what is wrong
- a link to the manufacturer's datasheet, and the page that shows it

## Credits

- **DigiKey** made the original library and supplied its part information.
- **Damien LaRocque** converted the library to KiCad 10.
- **Handmade Electronics** maintains this copy.
- **The KiCad library team** made just under half of the 3D models. They are stored in this library under the same [CC-BY-SA 4.0 license with an exception](https://www.kicad.org/libraries/license/). We shortened the legs on eleven of them.

## License

The library is licensed under [CC-BY-SA 4.0, with an exception](LICENSE.md). You can use it in any design, including commercial and closed ones, without sharing your design or giving credit. If you share the library itself, changed or not, you must keep the same license and the credits.
