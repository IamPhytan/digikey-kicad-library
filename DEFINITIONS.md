# Definitions

These are the words we use in the [README](README.md) and the [change log](CHANGELOG.md). They are in alphabetical order.

| Word | Meaning |
|---|---|
| **Center pad** | A large pad under the middle of a chip. It carries heat or ground current into the board. |
| **Copper fill** | A large area of copper that fills the space between traces. It is usually connected to ground. |
| **Copper ring** | The copper around a hole. If the ring is too thin, the board manufacturer may not be able to make the hole properly. |
| **Courtyard** | An outline around a part. KiCad uses it to warn you when two parts are too close together. It is not printed on the board. |
| **Cutout** | An opening in the board itself. |
| **Fabrication layer** | A drawing of the part that helps people who assemble the board. It is not printed on the board. |
| **Footprint** | The copper pads, holes and outlines that a part needs on the board. |
| **Ground plane** | A large area of copper connected to ground. |
| **IDF** | A file format that carries the board and the heights of its parts to mechanical design software. |
| **Manufacturer** | The company that makes the part. The **board manufacturer** is the company that makes your circuit board. |
| **Mask**, or **solder mask** | The coating, often green, that covers the copper where you do not want solder. |
| **Module** | A small ready-made board, such as a radio, that you solder onto your own board. |
| **No-copper area** | An area where the manufacturer says to leave out some or all copper, often under an antenna or a sensor. Each entry in the change log says what to leave out, and on which layers. |
| **Non-component pad** | Copper in a footprint that no part is soldered to. |
| **Our choice** | The manufacturer does not give this size or position, so we chose it ourselves. |
| **Pad** | A piece of bare copper that a part is soldered to. |
| **Pin map** | A list in a symbol that says which pad each pin connects to. It lets one symbol use footprints with different pad numbers. |
| **Pin pad** | A pad for one of the part's pins, as opposed to the center pad. |
| **Plain hole** | A hole with no copper inside. It is often used to hold a part in position. |
| **Plated hole** | A hole with copper on its inside wall. It can connect the layers of the board. |
| **Rules check** | KiCad's test for mistakes on a board, such as copper that is too close together. KiCad calls it the Design Rules Checker, or DRC. |
| **Schematic** | The drawing that shows how the parts are connected. |
| **Shield** | Metal around a part that blocks electrical noise. A connector's metal shell is often its shield. |
| **Silkscreen** | The text and lines printed on the board. |
| **Simple 3D body** | A plain block with the outline and height of the part. |
| **Solder paste** | Solder in paste form. It is put on the pads before the parts are placed, and melts when the board is heated. |
| **Symbol** | The drawing of a part in the schematic. |
| **Top layer** | The copper on the side of the board where the part sits. |
| **Trace** | A thin line of copper that connects pads. KiCad calls it a track. |
| **Via** | A small plated hole that carries current or heat from one layer of the board to another. |

Endings in part names, such as `_NRND`, are explained in the [README](README.md#name-endings). So is [what the version name means](README.md#what-the-version-name-means).
