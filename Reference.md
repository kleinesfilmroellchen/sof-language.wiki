# Language Reference

This page (hopefully) details every feature of the SOF programming language.

## Types

SOF currently has the following types:

- Value: Base type of all other types; the reference implementation calls this `Stackable`.
- Callable: Super type of all types invokable with the call operator `.` All Primitives are Callable and return their own value, except for Boolean (see below).
- Number: Base type for number types. Arithmetic operations only operate on Numbers.
- Integer: normal integral positive/negative Number. The reference implementation uses 64-bit storage, but this is not mandatory. Ideally, Integers have no limit on their size other than memory.
- Decimal: floating point Number, 64 bits. May be indefinitely precise.
- Boolean: Truth value, either `true` or `false`, the basis of program control flow. When called (future) it takes two elements from the stack and returns the lower one if it is `true`, or the higher one if it is `false`.
- String: piece of text, infinitely long (memory-limited), all unicode characters/code points supported.
- CodeBlock: A code block created with curly braces; contains SOF code to be executed in a safe environment (the lower stack is protected from access by the code inside the code block). The most basic Callable that is more 'complex' in nature; therefore, it is often used to compose operations and Callables that require other Callables.
- Function (future): A combination of a CodeBlock to be executed and a positive integer amount of arguments, possibly 0. When called, protects its internals more fully through the use of a FD and places its arguments above it on the stack to be used by its code.

## Errors

SOF throws a variety of errors when you mess something up. Currently, errors cannot be caught; for the possibility of adding this feature later, the `except` PT is reserved.

### SyntaxError

The input is not correct SOF syntax. This will occur:

- on unclosed strings, block comments and braces
- on too many closing braces
- on wrong Integer, Boolean and Decimal literals
- on invalid identifiers

### TypeError

An operation was attempted on incompatible or unsupported types. This will occur:

- on any native operation that has typed arguments
- on PTs that require specific types. E.g.: `def`, call operator.

### NameError

It was attempted to retrieve the value of an identifier that is not defined in the current scope(s).

### ArithmeticError

An illegal mathematical operation was attempted: mostly divide by zero or its derivatives.

### StackAccessError

An operation attempted an illegal modification of the Stack:

- The end of the stack was reached; accessing the GNT/NNT is not allowed.
- A FD/SD was reached; Stack access beyond them is not allowed.

### StackSizeError

(future) The Stack has reached a maximum feasible size. This will most likely only occur on recursive programs with deep recursion levels.

## Operations

Every stack operation is listed with its arguments, the stacklowest argument first, and its return value description. No return value section means that this operation places nothing on the stack.

### `.` (call operator)

**Arguments** < tocall: Callable, possibly more

**Return value** < any value or none

Calls the topmost element of the stack. Each type exhibits its own behavior when called, but the most basic are:

- Most primitives return themselves.
- Calling an identifier looks up that identifier's value in the innermost scope that has the identifier defined, or throws a `NameError` if that fails.
- Calling a namespace looks up the next stack element, an identifier, in that namespace. This process is recursive, although currently namespaces cannot be nested.
- Calling a function executes it and consumes the specified number of arguments from the stack. The return value of the function is placed on the stack.
- Calling a code block executes it. There are neither arguments nor a return value.

### `+` (add operator)

**Arguments** < left: Number < right: Number

**Return value** < Mathematically: `left + right`: Number

Computes the sum of the two arguments. The result is an Integer if both arguments are Integers and a Decimal if any argument is a Decimal. Throws `TypeError` if any of the arguments has a non-number type.

### `-` (subtract operator)

**Arguments** < left: Number < right: Number

**Return value** < Mathematically: `left - right`: Number

Computes the difference between the two arguments. The result is an Integer if both arguments are Integers and a Decimal if any argument is a Decimal. Throws `TypeError` if any of the arguments has a non-number type.

### `*` (multiply operator)

**Arguments** < left: Number < right: Number

**Return value** < Mathematically: `left · right`: Number

Computes the product of the two arguments. The result is an Integer if both arguments are Integers and a Decimal if any argument is a Decimal. Throws `TypeError` if any of the arguments has a non-number type.

### `/` (divide operator)

**Arguments** < left: Number < right: Number

**Return value** < Mathematically: `left ÷ right`: Number

Computes the result of the first argument divided by the second argument. The result is an Integer (division) if both arguments are Integers and a Decimal (division) if any argument is a Decimal. Throws `TypeError` if any of the arguments has a non-number type. Throws `ArithmeticError` if the right argument is zero.

### `<`, `>`, `>=`, `<=` (comparison operators)

**Arguments** < left: Number < right: Number

**Return value** < Result of the comparison: Boolean

Compares the two arguments, always in the form `left <comp> right`. The operators are less than, greater than, less than or equal, greater than or equal, respectively. This operation throws a `TypeError` if any of the arguments is not a Number.

### `=`, `/=` (equality operators)

**Arguments** < left < right

**Return value** < Whether the values are equal/unequal: Boolean

Checks whether the two arguments are equal or not equal, respectively. Two arguments are compared using the following algorithm:

- If both arguments are Numbers: Check whether their numeric value is equal. Integers are converted to Floats if at least one of the arguments is a Float.
- If both arguments are Booleans: Check whether they represent the same truth value.
- If both arguments are Strings: Check if every single one of their characters match in order.
- If both arguments are CodeBlocks: Check if their code (AST or string) matches. (Do not rely on this)
- If both arguments are Functions: Check if they represent the same function, i.e. their ID or pointer matches.
- If both arguments are Objects: Check if their nametables contain the same value for each key and whether they contain the same list of keys. The values are checked with this same algorithm.

### `and`, `or`, `xor` (binary logic operators)

**Arguments** < left < right

**Return value** < result of the operation: Boolean

Compares the two operators according to their Boolean value: All values except 0, 0.0 and 

### `not` (negation operator)

### `def` (definition operator)

**Arguments** < value: Value < name: Identifier

Modifies the LNT by setting the key-value pair `name: value`. This means that now the value of the identifier `name` is "defined" to be the value `value`, hence the name. Will overwrite any existing binding to `name`.

### `function` (function definition operator)

**Arguments** < code: CodeBlock < argcount: Integer

Creates a function with `argcount` arguments. Usually, it is then `def`'d or `globaldef`'d with a name.

### `globaldef` (global definition operator)

Exactly the same as `def`, but always defines into the GNT (or NNT, if it exists, which will hide the GNT as always).

### `input` (string input function)

**Return value** < the token read from stdin: String

Reads one word, i.e. everything in the standard input up to the first (unicode) whitespace character, without trailing or leading whitespace characters.

### `inputln` (line string input function)

**Return value** < the line read from stdin without line terminator(s): String

Reads one line (any combination of line separators end one line) from standard input.

### `write` (output function)

**Arguments** < output: String

Writes the argument to standard output.

### `writeln` (output function w/ line break)

**Arguments** < output: String

Writes the argument to standard output and terminates the line.

