`Compiler Command`s are functions whose implementations are *compiler defined*. In the Terumi compiler, the Terumi compiler leaves it up to a *compiler target* to decide all of the compiler commands and how they're implemented. In this section, every compiler command will be listed.

Compiler commands look identical to functions, but the name is prefixed with an `@` symbol, eg. `@println("Hello, World!")` (similar to rust macros, `println!("Hello, World!")`)

In Terumi, all "syntax" gets translated to compiler calls. Things like `1 == 2` get mapped into a call to `@operator_equal_to(1, 2)`, or `@/dotnet --version` gets mapped to `@command("dotnet --version")`. The "syntax" of each command, if it has any, is specified in their documentation.

In Terumi, if an unknown compiler command is called, this will be replaced with a call to `@panic` stating an unknown compiler call. It is highly recommended to avoid making compiler calls yourself, as they are subject to change for each compiler target. Wrapper libraries over compiler commands are one way to ensure version stability.

List of compiler commands in the Terumi compiler:
- [`string @target_name()`](target_name)
- [`? @panic(string message)`](panic)
- [`bool @is_supported(string feature)`](is_supported)
- [`@println(string message)`](println)
- [`@command(string command)`](command)
- [`bool @operator_and(bool left, bool right)`](operator_add)
- [`bool @operator_or(bool left, bool right)`](operator_or)
- [`bool @operator_not(bool value)`](operator_not)
- [`bool @operator_equal_to(? left, ? right)`](operator_not_equal_to)
- [`bool @operator_not_equal_to(? left, ? right)`](operator_not_equal_to)
- [`bool @operator_less_than(number left, number right)`](operator_less_than)
- [`bool @operator_greater_than(number left, number right)`](operator_greater_than)
- [`bool @operator_less_than_or_equal_to(number left, number right)`](operator_less_than_or_equal_to)
- [`bool @operator_greater_than_or_equal_to(number left, number right)`](operator_greater_than_or_equal_to)
- [`? @operator_add(? left, ? right)`](operator_add)
- [`number @operator_negate(number value)`](operator_negate)
- [`number @operator_subtract(number left, number right)`](operator_subtract)
- [`number @operator_multiply(number left, number right)`](operator_multiply)
- [`number @operator_divide(number left, number right)`](operator_divide)
- [`number @operator_exponent(number left, number right)`](operator_exponent)
- [`string @string_substring(string value, number index, number count)`](string_substring)
- [`number @string_length(string value)`](string_length)