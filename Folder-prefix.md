[Folder prefix.css](<../blob/main/Folder prefix.css>)

Add a hidden prefix to folder names, which can be used to manually rearrange the order of folders.

The prefix is whatever is matched by the [`::first-letter`](https://developer.mozilla.org/en-US/docs/Web/CSS/::first-letter) pseudo-element.

> **Punctuation that precedes or immediately follows the first letter is included in the match.** Punctuation includes any Unicode character defined in the open (Ps), close (Pe), initial quote (Pi), final quote (Pf), and other punctuation (Po) classes.

https://github.com/zamsyt/obsidian-snippets/assets/102934832/486c3161-9ea2-4904-b6ec-2e16e06ccc03

Examples of valid prefixes (some silly):
- `A`, `z`, `9`, `_`, `π`
- `A.`
- `(2)`
- `*A*`
- `))A()(()(`
- `**_********`
- `🏆️`, `(🤖)` (⚠️ An emoji works as a prefix, however, editing the folder name seems to be very glitchy with them)

![image](https://github.com/zamsyt/obsidian-snippets/assets/102934832/b327718b-2139-458f-b67f-556af79ecc59)

Prefixes with multiple "letters" are not supported:
- ❌ `(word)`
- ❌ `001`
- ❌ `(001)`

You can use [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) to configure when the prefix is shown.

## Changelog

- v0.1.1 - Style the folder prefix in the breadcrumbs at the top of a note