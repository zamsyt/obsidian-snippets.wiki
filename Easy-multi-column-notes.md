[Easy multi-column notes.css](<../blob/dev/Easy%20multi-column%20notes.css>)

**Note:** (as of v0.1) Reading view support requires [Contextual Typography](https://github.com/mgmeyers/obsidian-contextual-typography)

Add columns to notes. Separate columns using two consecutive horizontal lines:
```md
First column

---
---

Second column
```

Support for up to 5 columns by default (this can be changed using the `$max-columns` variable in the [scss source](<../blob/dev/src/multicol.scss>))

## Known issues

- Notes spanning multiple pages do not work as expected
