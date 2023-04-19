Indent headings (and text under them)

This snippet is experimental

## Second version
[Indent headings.css](<../blob/dev/Indent headings.css>)

This is the newer, (hopefully) more reliable version.

Indent depth can be can be changed with the pixel value on [line 4](https://github.com/zamsyt/obsidian-snippets/blob/dev/Indent%20headings.css#L4).

The number of headings per note this handles is limited, but the limit is easily increased by modifying the `$max-headings` variable in the [SCSS source](<../blob/dev/src/Indent headings.scss>). I've set the default value to 10 for now.

NB: Increasing the variable makes the snippet bigger.

## First version
**Warning:** This version is buggy. Not recommended.

[Indent headings (counter).css](<../blob/dev/Indent headings (counter).css>)

This is the first version of the snippet (using a counter).