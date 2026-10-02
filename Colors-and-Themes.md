# Colors and Themes

Every view TinyPPI draws — the overlay, the Dolby Vision metadata view, the
VS10 dialog, the codec logos and the channel graphic — has its own complete set
of colors. There are **67 color settings**, each paired with an **opacity
slider**.

> The browser [web dashboard](Web-Dashboard) has its own themes (Dark,
> Dark adaptive, Midnight), chosen on its settings tab — see
> [Web Dashboard](Web-Dashboard#themes).

---

## Choosing a color

1. Open the add-on settings and go to the category of the view
   (**TinyPPI overlay**, **DV metadata**, **Codec logos**, **VS10 dialog**,
   **Channels**).
2. Select a color row. Kodi's **color picker** opens with TinyPPI's palette:
   every tile has a name, and the default tile is marked **(Default)**.
3. Pick a tile. The row now shows a dot in that color and its name, so the
   settings list always tells you which color is in force.

The change applies at once — even to a TinyPPI view that is open at the time.
Cancelling the picker leaves the setting unchanged.

### Any color as HEX

The **last tile** of every picker is **HEX color**. It opens the keyboard with
the current color's 6-digit HEX code pre-filled (for example `FF5733`; a
leading `#` is accepted). Confirm to apply it; the row then reads `#FF5733`.

- An invalid code falls back to the setting's default color and shows
  *"Invalid HEX color – using the default color"*.
- A valid code shows *"Custom color applied"*.

### Opacity

The color supplies the RGB value; the **Transparency** slider beside it
supplies the alpha, from **0 %** (invisible) to **100 %** (opaque). This is why
the palette needs no semi-transparent variants: any color can be made subtle
with its slider.

Two opacities have side effects:

- **TinyPPI overlay → Background → Transparency = 0 %** hides the header title,
  the header icon and the separator lines too, leaving only the readings on
  the picture.
- **Global background** sliders default to **0 %** (off). Raise one to dim the
  whole picture behind that view.

---

## How colors reach the skin

At start-up and whenever a color changes, the service resolves every color
setting to an `AARRGGBB` value and publishes it as a property of Kodi's Home
window, for example `Window(10000).Property(TinyPPI.OutputColor)`. The skin
files read these properties, which is why changes show up without reopening a
view. The full list of property names is on the [Architecture](Architecture)
page.

---

## Palettes

There are two main palettes of 50 colors each.

### Text palette

Used by text, icons, logos, highlights, the scrollbar and most indicator
colors (48 settings):

| # | Name | HEX | # | Name | HEX |
|---|---|---|---|---|---|
| 1 | White | `EDEDED` | 26 | Crimson | `FF5252` |
| 2 | Light gray | `E0E0E0` | 27 | Brown | `BCAAA4` |
| 3 | Light red | `FF8A80` | 28 | Olive | `DCE775` |
| 4 | Light orange | `FFCC80` | 29 | Slate | `B0BEC5` |
| 5 | Light yellow | `FFFF8D` | 30 | Silver | `CFD8DC` |
| 6 | Light green | `B9F6CA` | 31 | Peach | `FFCCBC` |
| 7 | Light cyan | `84FFFF` | 32 | Tangerine | `FFB74D` |
| 8 | Light blue | `82B1FF` | 33 | Mustard | `E4C441` |
| 9 | Light purple | `E1BEE7` | 34 | Chartreuse | `E6EE9C` |
| 10 | Light pink | `FF80AB` | 35 | Forest | `81C784` |
| 11 | Coral | `FF8A65` | 36 | Emerald | `69F0AE` |
| 12 | Salmon | `FFAB91` | 37 | Spring | `B2FF59` |
| 13 | Amber | `FFD54F` | 38 | Aqua | `18FFFF` |
| 14 | Gold | `FFE082` | 39 | Turquoise | `64FFDA` |
| 15 | Lime | `CCFF90` | 40 | Cerulean | `4FC3F7` |
| 16 | Mint | `A7FFEB` | 41 | Cobalt | `536DFE` |
| 17 | Teal | `80CBC4` | 42 | Periwinkle | `B39DDB` |
| 18 | Sky blue | `80D8FF` | 43 | Plum | `CE93D8` |
| 19 | Azure | `40C4FF` | 44 | Orchid | `BA68C8` |
| 20 | Indigo | `8C9EFF` | 45 | Raspberry | `FF4081` |
| 21 | Violet | `B388FF` | 46 | Watermelon | `FF5C8D` |
| 22 | Lavender | `D1C4E9` | 47 | Scarlet | `FF6E40` |
| 23 | Magenta | `EA80FC` | 48 | Sand | `D7CCC8` |
| 24 | Fuchsia | `F48FB1` | 49 | Pistachio | `C5E1A5` |
| 25 | Rose | `F06292` | 50 | Cadet | `90A4AE` |

### Background palette

Used by every **Background** and **Global background** setting — overlay,
metadata view, VS10 dialog, codec-logo panels and the Dolby Vision channel
box (10 settings). These are deep shades meant to sit behind text. The tile in
the picker is drawn a little lighter than the color itself, so it stays
recognisable on screen.

| # | Name | HEX | # | Name | HEX |
|---|---|---|---|---|---|
| 1 | Charcoal | `15181A` | 26 | Midnight | `0D0D14` |
| 2 | Black | `000000` | 27 | Espresso | `1A1410` |
| 3 | Dark red | `1A0E0E` | 28 | Onyx | `121212` |
| 4 | Dark orange | `1A130A` | 29 | Graphite | `1C1C1E` |
| 5 | Dark yellow | `1A180A` | 30 | Steel | `1A1D20` |
| 6 | Dark green | `0E1A0E` | 31 | Dark peach | `1F1410` |
| 7 | Dark cyan | `0A1A1A` | 32 | Dark tangerine | `1F1608` |
| 8 | Dark blue | `0E121A` | 33 | Dark mustard | `1C1808` |
| 9 | Dark purple | `140E1A` | 34 | Dark chartreuse | `181C0A` |
| 10 | Dark gray | `242424` | 35 | Dark forest | `0E1A10` |
| 11 | Dark teal | `0A1A18` | 36 | Dark emerald | `0A1A12` |
| 12 | Dark sky | `0A151A` | 37 | Dark spring | `101C0A` |
| 13 | Dark indigo | `10121F` | 38 | Dark aqua | `0A1C1C` |
| 14 | Dark violet | `17101F` | 39 | Dark turquoise | `0A1C18` |
| 15 | Dark magenta | `1A0E1A` | 40 | Dark cerulean | `0A161F` |
| 16 | Dark pink | `1F0E16` | 41 | Dark cobalt | `0E1020` |
| 17 | Dark rose | `1F0E12` | 42 | Dark periwinkle | `15101F` |
| 18 | Dark brown | `1A130F` | 43 | Dark plum | `1A0F1C` |
| 19 | Dark olive | `15170A` | 44 | Dark orchid | `180E1A` |
| 20 | Dark lime | `121A0A` | 45 | Dark raspberry | `1F0A14` |
| 21 | Dark mint | `0A1A14` | 46 | Dark watermelon | `1F0A12` |
| 22 | Dark azure | `0A171F` | 47 | Dark scarlet | `1F0E0A` |
| 23 | Dark slate | `12171A` | 48 | Dark sand | `1A1714` |
| 24 | Dark navy | `0A0E1A` | 49 | Dark pistachio | `141A0E` |
| 25 | Dark maroon | `1F0A0A` | 50 | Dark cadet | `12171A` |

### Variants of the text palette

A few settings use the text palette with a different first tile:

| Setting(s) | First tile | Notes |
|---|---|---|
| **Separator line** (overlay, metadata view, VS10 dialog), **Selection** (metadata view) | named *White*, but resolves to a neutral gray (`808080`) | Default opacity 15 %. |
| **Detail** (dimmed values in parentheses) | White | Default opacity 70 %. |
| **Layout** and **Channels** (channel graphic) | pure white (`FFFFFF`) | Leaves the artwork untinted. |
| **Selection** (VS10 dialog, focused button) | pure white (`FFFFFF`) | |
| **Selection text** (VS10 dialog) | **Black** (`000000`), then White | Black is the default, for contrast on the white focus bar. |

---

## Default colors

Most elements default to **White** text on a **Charcoal** background at 98 %.
The exceptions:

| Element | Default |
|---|---|
| **Changed values** (overlay and metadata view) | Light blue `82B1FF` |
| **Conversion (yes)**, **FEL tag**, conversion dot, FEL pill | Forest `81C784` |
| **Conversion (no)** | Crimson `FF5252` |
| **MEL tag**, MEL pill | Tangerine `FFB74D` |
| **Selection text** (VS10 dialog) | Black `000000` |

| Default opacity | Elements |
|---|---|
| 0 % | Every **Global background** |
| 15 % | Separator lines, metadata selection bar |
| 20 % | *Other Dolby Vision* pill (codec logos) |
| 33 % | Channel **Layout** |
| 35 % | Codec-logo **Divider** |
| 70 % | **Detail** |
| 98 % | Every **Background** |
| 100 % | Everything else |

Each setting is listed with its ID and default in the
[Settings Reference](Settings-Reference).

---

## Upgrading from versions before 2.14.0

Before 2.14.0 colors were picked from 50-entry lists and stored as a palette
number, and custom HEX colors were kept in a separate
`addon_data/script.tinyppi/custom_colors.json` (stored as `999`). On the first
start of 2.14.0 or later the service rewrites every such value into the new
form, carries custom colors over, and removes the JSON file. The log then
contains:

```
TinyPPI [service]: carried N color setting(s) over to the color picker
```

Nothing has to be done by hand. A value that cannot be read falls back to the
setting's **default** color — never to plain white, which would make a
highlight invisible.

---

## Resetting colors

To reset a single color, open its picker and choose the tile marked
**(Default)**, then set its **Transparency** back to the default listed above.

To reset **all** settings, close Kodi's settings dialog, delete
`/storage/.kodi/userdata/addon_data/script.tinyppi/settings.xml` (note your
dashboard token first if you want to keep it) and restart Kodi.
