# Stepnote demo vault

A small Obsidian vault for trying out [Dance Step](https://github.com/nikkomiu/obsidian-dance-step), the plugin that draws
[Stepnote](https://github.com/stepnote-dev/stepnote-js) dance figures as footprint diagrams. The plugin is
already included in the vault, so there is nothing to install.

## Open it

1. Download or clone this repo.
2. In Obsidian, choose **Open folder as vault** and pick the folder.
3. When Obsidian asks, turn off Restricted Mode and trust the author, so the bundled plugin can run.
4. Open a note and press **Play**.

Needs Obsidian 1.13 or later.

## What is in it

| Note | Shows |
| --- | --- |
| `Paso doble/Appel and attack` | Movement view: weight, body path, holds and arm positions, a stamp note on a step |
| `Rumba/Fan and hockey stick` | In-place cards: one panel per step, with hold changes called out |
| `Samba/Travelling voltas` | A figure that travels, with a change of hold part-way |
| `Tango/Midnight tango` | A routine: one lap of a 10 × 7 m floor, built from the figures in `Tango/Figures` |

Switch between views with the **Movement / In place / Floor plan** menu and the **View** menu in each block's toolbar,
or open the editor with the pencil button to change a figure with the mouse. The plain text behind every diagram is
shown with Obsidian's edit-code button.

The syntax is documented in the [Stepnote library](https://github.com/stepnote-dev/stepnote-js/blob/main/docs/syntax.md).
The bundled plugin is a release build of Dance Step 0.3.1; the colours in
`.obsidian/plugins/dance-step/data.json` are a bolder palette than the default.
