[Easy multi-column notes.css](<../blob/main/Easy%20multi-column%20notes.css>)

**Note:** Reading view support requires [Contextual Typography](https://github.com/mgmeyers/obsidian-contextual-typography)

Add columns to notes. Separate columns using two consecutive horizontal lines:
```md
First column

---
---

Second column
```

Support for up to 6 columns by default (this can be changed using the `$max-columns` variable in the [scss source](<../blob/main/src/multicol.scss>))

https://user-images.githubusercontent.com/102934832/230377504-a1c40c6e-5f06-4cf0-b160-a88e9c83adb9.mp4

## Notes

- Requires Obsidian installer v1.1.9+
- Release v0.4 - Added support for multi-column embeds
- Release v0.5 - You can now add columns to callouts
- Works in Live Preview natively, and in Reading view with the [Contextual Typography](https://github.com/mgmeyers/obsidian-contextual-typography) plugin installed (Source mode is no longer affected in v0.5.4+)

### Known issues

- Navigation with up and down arrows, and the mouse, is buggy in multi-column notes
- Multi-column notes spanning multiple pages do not work as expected
- Minimal theme: Columns don't work in reading view with "Readable line length" on. Here's a [patched version of the snippet](https://github.com/zamsyt/obsidian-snippets/blob/multicol/patch/issue-3/minimal-theme-fix/Easy%20multi-column%20notes.css) that works with Minimal