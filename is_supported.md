# `bool @is_supported(string feature)`

## Parameters:

### `string feature`

The feature to be tested, if it's supported. This is the name of a compiler command.

## Description:

Returns `true` if the feature exists on a compiler target, and `false` if it doesn't. There may be compiler commands on specific targets, which would be necessary for a library to check if it exists on a target to slim down their code size and be more performant on a target.