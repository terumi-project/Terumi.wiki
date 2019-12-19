# `? @panic(string message)`

## Parameters:

### `string message`

The message to be printed to the screen upon panic.

## Description:

This compiler command won't return after being called. In the current compiler, it practically returns `void`, but in the deeper stages of the compiler, it's possible to have a value assigned to it (not that it matters, since the function won't return after being called).

| Compiler Target | Behavior |
| :-- | :-- |
| Powershell | Throws the `message` as an exception |
| Bash | Uses ANSI escape codes to print a red `[ERR]` which prefixes the `message`. |
| C | Prints `[PANIC] panic in user code: '%s'` where `%s` is `message`. |