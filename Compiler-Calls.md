`Compiler Command`s are functions whose implementations are *compiler defined*. In the Terumi compiler, the Terumi compiler leaves it up to a *compiler target* to decide all of the compiler commands and how they're implemented. In this section, every compiler command will be listed.

Compiler commands look identical to functions, but the name is prefixed with an `@` symbol, eg. `@println("Hello, World!")` (similar to rust macros, `println!("Hello, World!")`)

In Terumi, all syntax gets translated to compiler calls. Things like `1 == 2` get mapped into a call to `@operator_equal_to(1, 2)`, or `@/dotnet --version` gets mapped to `@command("dotnet --version")`.

List of compiler commands in the Terumi compiler:
- `string @target_name()`
- `? @panic(string message)`
- `bool @is_supported(string feature)`
- `@println(string message)`
- `@command(string command)`
- `bool @operator_and(bool left, bool right)`
- `bool @operator_or(bool left, bool right)`
- `bool @operator_not(bool value)`
- `bool @operator_equal_to(? left, ? right)`
- `bool @operator_not_equal_to(? left, ? right)`
- `bool @operator_less_than(number left, number right)`
- `bool @operator_greater_than(number left, number right)`
- `bool @operator_less_than_or_equal_to(number left, number right)`
- `bool @operator_greater_than_or_equal_to(number left, number right)`
- `number @operator_add(number left, number right)`
- `number @operator_negate(number value)`
- `number @operator_subtract(number left, number right)`
- `number @operator_multiply(number left, number right)`
- `number @operator_divide(number left, number right)`
- `number @operator_exponent(number left, number right)`
- `string @string_substring(string value, number index, number length)`
- `number @string_length(string value)`