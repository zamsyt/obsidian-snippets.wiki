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

## Notes

- Release v0.4 - Added support for multi-column embeds
- Release v0.5 - You can now add columns to callouts

### Known issues

- Multi-column notes spanning multiple pages do not work as expected
