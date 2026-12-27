# Kanagawa for T3 Code

Each variant has a theme file for the T3 Code web and desktop apps.

| Variant | Theme file | Appearance |
| ------- | ---------- | ---------- |
| Wave    | [wave.json](wave.json)     | Dark  |
| Dragon  | [dragon.json](dragon.json) | Dark  |
| Lotus   | [lotus.json](lotus.json)   | Light |

## Install

1. Download the `.json` file for your variant.
2. In T3 Code, open **Settings** > **Appearance**.
3. Select **Add theme**, then choose the file.

If you add one file at a time, T3 Code sets Wave or Dragon as your dark theme and Lotus as your light theme. If you add several files together, choose the themes yourself after the import.

To follow your system's light or dark mode, add Lotus and one dark variant, then select the system appearance.

Use **Add theme** instead of `t3 theme set`. The command publishes the interface colors but drops the syntax colors.

To update an installed theme, add the new file and select **Update existing**.

## Colors

The files set every T3 Code color role from the Kanagawa palette. The syntax colors follow the kanagawa.nvim highlights.

Each file also includes CSS for the chat. Thoughts are dim and italic, and an opened thought has a line beside it. Replies keep the full text color, with headings and links in the accent color. The CSS also sets the divider colors.

T3 Code themes can set the terminal's background, text, cursor, selection, and scrollbar. They can't set the 16 ANSI colors.

[`build.py`](../build.py) generates the files.

[All supported tools](../README.md)
