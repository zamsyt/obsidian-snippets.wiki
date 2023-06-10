[Indent headings.css](<../blob/main/Indent headings.css>)

Indent headings (and text under them)

Indent depth can be changed with the [pixel value on line 4](https://github.com/zamsyt/obsidian-snippets/blob/main/Indent%20headings.css#LL4C56-L4C60).

The number of headings per note this handles is limited, but the limit is easily increased by modifying the `$max-headings` variable in the [SCSS source](https://github.com/zamsyt/obsidian-snippets/blob/main/src/Indent%20headings.scss#L7). I've set the default value to 10 for now. NB: Increasing the variable makes the snippet bigger.

![image](https://github.com/zamsyt/obsidian-snippets/assets/102934832/bd1312a4-6e66-43e6-a8d4-680ed8c89b60)

## Old version (archived)
**Warning:** This version is buggy. Not recommended.

[Indent headings (counter).css](<../blob/archive/archive/Indent headings (counter).css>)

This was the first implementation of the snippet (using a counter).