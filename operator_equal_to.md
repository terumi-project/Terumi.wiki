# `bool @operator_equal_to(? left, ? right)`

## Parameters:

### `? left`

The left hand.

### `? right`

The right hand.

## Syntax:

This command has syntax:

`left == right` -> `@operator_equal_to(left, right)`

## Description:

This function works on various, unknown inputs, and determines if they are equal.

For any non primitives (not boolean, string, or number) *reference equality* is at play. Reference equality is super easy to implement. In the future, this *may* change.