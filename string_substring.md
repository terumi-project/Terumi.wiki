# `string @string_substring(string value, number index, number count)`

## Parameters:

### `string value`

The string to create a substring of.

### `number index`

The starting index to begin taking characters at.

### `number count`

The amount of characters to take.

## Description:

This returns a string from the specified string.

Examples:
- `@string_substring("Why, Hello World!", 5, 12)` -> `"Hello World!"`
- `@string_substring("Illegal, that is.", 2, 15)` -> `"legal, that is."`