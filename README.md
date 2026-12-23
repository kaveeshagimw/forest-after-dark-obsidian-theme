# Forest After Dark

A nature-inspired dark theme for [Obsidian](https://obsidian.md) that isn't another black-and-purple setup. It uses deep forest green, sage and moss accents, warm cream text, muted olive highlights, soft borders and elegant serif headings.

Forest After Dark is free and always will be. If it has made your vault a nicer place to think, you can [buy me a coffee](https://buymeacoffee.com/kaveeshaonobsidian). It helps me keep this theme working as Obsidian changes, and make the next one.

<a href="https://www.buymeacoffee.com/kaveeshaonobsidian"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

![Forest After Dark](./images/gallery-reading.png)

![Forest After Dark in light mode](./images/gallery-light-reading.png)

<details>
<summary>More screenshots</summary>

**Checklists, leaf bullets and woodland callouts**

![Checklists, leaf bullets and woodland callouts](./images/gallery-lists.png)

**Callouts, code and footnotes**

![Callouts, code and footnotes](./images/gallery-callouts.png)

**Graph view: the wood wide web**

![Graph view: the wood wide web](./images/gallery-graph.png)

**Light mode: checklists and leaf bullets**

![Light mode: checklists and leaf bullets](./images/gallery-light-lists.png)

**Light mode: callouts and code**

![Light mode: callouts and code](./images/gallery-light-callouts.png)

**Light mode: the wood wide web**

![Light mode: the wood wide web](./images/gallery-light-graph.png)

</details>

## What it looks like

- **A wood after sunset.** Warm cream text on deep forest green, with a faint paper grain and a little mist gathered at the top of each note.
- **Each note type gets its own plant.** Mark a note as an idea, a journal entry or a project and it takes that plant's colour: fern, moss, bracken and more. See [Note types](#note-types).
- **Elegant serif headings** over a clean sans for reading. Smaller headings drop to spaced capitals, like the captions in a field guide.
- **Soft borders, rounded clearings.** Callouts, code and menus sit in gently tinted panels.
- **Small botanical details.** Leaf-shaped bullets, contents-page numbering (`01 /`), a fleuron on horizontal rules, and a contour map behind the graph view.
- **Woodland callouts:** `[!sprout]`, `[!leaf]`, `[!bloom]`, `[!canopy]`, `[!fog]`, `[!thorn]`, `[!season]`.
- **A light mode**, done as the same wood in morning fog: deep green ink on warm paper.
- Styled throughout: file explorer, tabs, command palette, properties, tags, search, graph view, canvas and the empty tab. Covers Dataview, Kanban and Calendar, with passes for mobile and print.

## Note types

Add a class to a note's properties and the note takes that plant's accent. Its headings, links, checkboxes, bullets and quote line all change colour, and a small label appears above the title.

```yaml
---
cssclasses: idea
---
```

You can name the plant or the purpose. Both give the same colour:

| Plant | Purpose | Colour |
| --- | --- | --- |
| `fern` | `idea` | fresh green |
| `moss` | `journal` | moss green |
| `bracken` | `project` | autumn brown |
| `lichen` | `reference` | grey-green |
| `heather` | `person` | dusky purple |
| `birch` | `meeting` | pale bark |
| `chanterelle` | `reading` | mushroom gold |
| `rowan` | `task` | berry red |
| `juniper` | `archive` | blue-green |

Notes without a type use the default accent, which you can change in Style Settings.

## Installing

**From Obsidian:** Settings → Appearance → Themes → Manage, search for *Forest After Dark*, then Install and use.

**By hand:** make a folder named `Forest After Dark` in your vault's `.obsidian/themes/`. Put `theme.css` and `manifest.json` from the [latest release](../../releases/latest) in it, then pick the theme under Settings → Appearance.

## Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to tune the theme. You can:

- choose the default accent (sage, moss, olive or lichen)
- turn off the paper grain or the mist
- hide the note-type label while keeping the colour
- change the heading, reading, interface and monospace fonts
- switch the reading text to a book serif
- set titles in spaced capitals

The theme works without the plugin and uses its defaults.

## Fonts

The theme bundles no fonts and fetches nothing. It uses the first of these that your system has:

- Headings: **Cormorant Garamond**, EB Garamond, Garamond, Palatino or Georgia
- Reading and interface: **Manrope**, Inter, or your system's sans-serif
- Small labels and code: **JetBrains Mono**, IBM Plex Mono, Cascadia Mono or Consolas

Cormorant Garamond and Manrope are free, and the theme looks best with them installed.

## Licence

[MIT](./LICENSE)
