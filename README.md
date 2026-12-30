**Your vault, your color.**

No plugins required. For the optional ribbon picker shown below, see [ColorChoice Palette on GitHub](https://github.com/denissamoylovla/colorchoice-palette).

![ColorChoice with overlapping vault windows and the optional palette picker](./images/cover.png)

Give each Obsidian vault a color so you can tell your windows apart at a glance. Choose an accent once and ColorChoice carries it through the editor, reading view, tabs, sidebars and menus. The theme works offline and needs no plugins.

| Mint · Light | Lavender · Dark |
| --- | --- |
| ![Mint workspace with a coastal survey note and Python example](./images/mint.png) | ![The same note in a dark lavender workspace](./images/lavender.png) |

## Pick a color

1. Open **Settings → Appearance** and select **ColorChoice** under **Themes**.
2. Set **Accent color** for this vault. Try mint for field notes and lavender for a research vault.
3. Choose a light or dark base color scheme. ColorChoice adjusts brightness for legibility, so the page may look lighter or darker than the accent swatch.

The active tab shares the page background. Inactive tabs sit on the sidebar shade. Code blocks have a separate surface, a thin border and syntax colors. Your font choices stay in place.

## Seven starting colors

Use these values in Appearance, or choose a preset in **Style Settings → ColorChoice → Palette** if you use the optional Style Settings plugin. Select **Obsidian accent** there to follow Appearance again.

| Palette | Hex |
| --- | --- |
| Mint | `#AADACA` |
| Lavender | `#C9B8EA` |
| Smoky Blue | `#A8C4E5` |
| Sand | `#E3C79E` |
| Dusty Rose | `#E6B2C3` |
| Bordeaux | `#8C2946` |
| Fire | `#F05A24` |

## Optional ribbon picker

ColorChoice Palette is a separate companion plugin. It adds a ribbon button for switching, naming and editing presets. While enabled, its selection takes priority over Style Settings. The theme works on its own.

## Add the palette button on mobile

Select the ColorChoice theme and enable the optional ColorChoice Palette plugin in this vault. On iPhone and Android, open **Settings → Interface → Navigation → Add a command** if available. Select **ColorChoice Palette: Choose palette**. Return to a note and tap the palette icon. On iPad, look for the palette icon in the left ribbon. You can also run the same command from the command palette.

## Manual installation

Download `manifest.json` and `theme.css` from the [latest release](https://github.com/denissamoylovla/colorchoice/releases/latest). Place both in `.obsidian/themes/ColorChoice/` inside your vault. Reload Obsidian and select ColorChoice in Appearance. Repeat for each vault you want to color.

## Compatibility and feedback

Requires Obsidian 1.16.0 or later. Tested with Obsidian 1.16.2 on macOS, Windows 11, Ubuntu 24.04 ARM64 and an Android 15 phone emulator. Mobile checks also covered iPhone and the landscape palette editor on iPad. Testing on a physical Android device is still pending.

If an accent looks wrong, open an issue with the accent hex value, color scheme, app version and operating system. Please remove private note content from screenshots.

ColorChoice is an independent community theme. The stylesheet makes no network requests, uses no external fonts and collects no data.

## License

[MIT](./LICENSE) covers the project code. Obsidian and its interface belong to their respective owners. This independent project is not affiliated with Obsidian.
