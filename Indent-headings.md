[Indent headings.css](<../blob/main/Indent headings.css>)

Indent headings (and text under them)

Indent depth can be changed with the pixel value on [line 4](https://github.com/zamsyt/obsidian-snippets/blob/main/Indent%20headings.css#L4).

The number of headings per note this handles is limited, but the limit is easily increased by modifying the `$max-headings` variable in the [SCSS source](<../blob/main/src/Indent headings.scss>). I've set the default value to 10 for now.

NB: Increasing the variable makes the snippet bigger.

## Old version
**Warning:** This version is buggy. Not recommended.

[Indent headings (counter).css](<../blob/archive/archive/Indent headings (counter).css>)

This was the first implementation of the snippet (using a counter).