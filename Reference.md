# Language Reference

This page details all builtin features of the SOF language and complements the specification in that it provides a detailed list of the core components without the "bigger picture".

## Types

SOF currently has the following types:

### Value
Base type of all other types; the reference implementation calls this `Stackable` (because it can sit on the stack).
### Callable
Technically speaking: Any type that can be operated on with the call operator `.`. But as this applies to every type, Callable is mostly used as a term to mean more complex types that actually execute logic when called. The most important callables are Identifier (performs nametable lookup), CodeBlock, and Function.
### Identifier
A specialized string-like type that can only contain specific characters (mostly letters and numbers). Used for name binding, i.e. the def and call operator families.
### Primitive
Any type that returns itself when called and can be specified with a simple literal. All the following basic data types are primitives.
#### Number
Base type for number types. Arithmetic operations only operate on Numbers.
##### Integer
Normal integral positive/negative Number. The reference implementation uses 64-bit storage, but this is not mandatory. Ideally, Integers have no limit on their size other than memory.
##### Float/Decimal
Floating-point Number, 64 bits in the reference implementation. May be indefinitely precise.
#### Boolean
Truth value, either `true` or `false`, the basis of program control flow. When called (future) it takes two elements from the stack and returns the lower one if it is `true`, or the higher one if it is `false`.
#### String
Piece of text, infinitely long (memory-limited), all Unicode characters/code points supported.
### CodeBlock
A code block created with curly braces; contains SOF code to be executed without a safe environment or arguments/return values. The most basic Callable that has user-definable behavior; therefore, it is often used to compose operations and Callables that require other Callables.
### Function
A combination of a CodeBlock to be executed and a positive integer amount of arguments, possibly 0. When called, protects its internals through the use of an FD and places its arguments above that on the stack to be used by its code.
### Object
A data collection like a nametable, with the difference that objects are user-creatable and do not behave in the role of stack delineation or as targets for `def`.

## Errors

SOF throws a variety of errors when you mess something up. Currently, errors cannot be caught; for the possibility of adding this feature later, the `except` PT is reserved.

### SyntaxError

The input is not correct SOF syntax. This will occur:

- on unclosed strings, block comments and braces
- on too many closing braces
- on wrong Integer, Boolean and Decimal literals
- on invalid identifiers

Syntax errors are unrecoverable, that is, they may never be caught.

### TypeError

An operation was attempted on incompatible or unsupported types. This will occur:

- on any native operation that has typed arguments.
- on PTs that require specific types. E.g.: `def`, call operator.

### NameError

It was attempted to retrieve the value of an identifier that is not defined in the current scope(s).

### ArithmeticError

An illegal mathematical operation was attempted: mostly divide by zero or its derivatives.

### StackAccessError

An operation attempted an illegal modification of the Stack:

- The end of the stack was reached; accessing the GNT/NNT is not allowed.
- An FD was reached; Stack access beyond it is not allowed.

### StackSizeError

(future) The Stack has reached the maximum feasible size. This will most likely only occur on recursive programs with deep recursion levels.

## Operations

Every stack operation is listed with its arguments, the stacklowest argument first, and its return value description. No return value section means that this operation places nothing on the stack. Get familiar with this argument and return type shorthand, it is used in all the documentation.

The family of call operators, presented first, are the only ones that have variable argument types.

### `.` (call operator)

**Arguments** < 0 or more < tocall: Callable

**Return value** < any value or none

Calls the topmost element of the stack. Each type exhibits its own behavior when called, but the most basic are:

- Most primitives return themselves.
- Calling an identifier looks up that identifier's value in the innermost scope that has the identifier defined or throws a `NameError` if that fails.
- Calling a namespace looks up the next stack element, an identifier, in that namespace. This process is recursive, although currently namespaces cannot be nested.
- Calling a function executes it and consumes the specified number of arguments from the stack. The return value of the function is placed on the stack.
- Calling a code block executes it. There are neither arguments nor a return value.

### `:` (doublecall/function invoke operator)

**Arguments** < 0 or more < tocall: Callable

**Return value** < any value or none

Calls the topmost element of the stack twice. I.e., after the first call, the now topmost element is immediately called again. Therefore, this PT is a shortcut that is exactly equivalent to (and faster than) `. .`. This is intended for convenient use of named functions, i.e. functions defined into a namespace. The first call will retrieve the function itself onto the stack, and the second call will execute it.

### `,` (fieldcall operator)

**Arguments** < object: Object < field: Callable

**Return value** < object < value

Executes a call on the object's nametable with the given field as a Callable to execute. The field is usually an identifier identifying a field value on the object in question. It can however be any sort of callable data, including callables that do not interact with their nametable. The object is left on the stack below the return value, making it easily available for further processing.

### `;` (methodcall operator)

**Arguments** < 0 or more < object: Object < tocall: Callable

**Return value** object < any value or none

Calls the topmost element of the stack twice, like `:`. Additionally, remembers the second element on the stack before the calls occur and places it back onto the stack below the return value of the second call. This is intended to be used with method-like named functions, functions that expect an object to operate on. This will leave the program with the result of the operation (possibly none), and the original object below it, which allows for it to be used further. The behavior of this operation cannot be duplicated without the use of the nametable, but is roughly equivalent to: `__tempvalue__ def dup __original_object__ def __tempvalue__ . : __original_object__ .`.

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

Computes the result of the first argument divided by the second argument. The result is an Integer (division with remainder) if both arguments are Integers and a Decimal (division) if any argument is a Decimal. Throws `TypeError` if any of the arguments has a non-number type. Throws `ArithmeticError` if the right argument is zero.

### `%` (modulus operator)

**Arguments** < left: Number < right: Number

**Return value** < Mathematically: `left mod right`: Number

Computes the result of the first argument modulus by the second argument. First, any Decimals are converted to Integers. Then, the remainder of the integer division of the two arguments is computed and returned. Throws `TypeError` if any of the arguments has a non-number type. Throws `ArithmeticError` if the right argument is zero.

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
- If both arguments are Strings: Check if every single one of their characters matches in order.
- If both arguments are Objects: Check if their nametables contain the same value for each key and whether they contain the same list of keys. The values are checked with this same algorithm.
- If both arguments are any other builtin value: Return false. This applies most importantly to CodeBlocks and Functions, as there is no simple way of determining their equality.

If the arguments aren't of the same type, upcasting is done, where Booleans upcast to Numbers and all other types upcast to Strings. This means that, for example, `"2" 2 =` holds true. For stricter equality, check the types first.

### `and`, `or`, `xor` (binary logic operators)

**Arguments** < left < right

**Return value** < result of the operation: Boolean

Compares the two operators according to their Boolean value: All values except 0, 0.0 and 

### `not` (negation operator)

**Arguments** < arg: Boolean

**Return value** < result of the negation: Boolean

Negates `arg`'s value; if it was true, it is now false, if it was false, it is now true.

### `constructor` (constructor creation operator)

**Arguments** < code: CodeBlock < args: Integer

**Return value** < constructor: Constructor

Creates a new object creation template by turning the code block into a constructor function. Inside the constructor's code block, `def`s can be used to initialize fields on the object's nametable. A new object can be created by executing the constructor; this is the earliest time that the code body is executed. Just like other functions, the constructor can obtain any number of arguments when called.

### `def` (definition operator)

**Arguments** < value: Value < name: Identifier

Modifies the LNT by setting the key-value pair `name: value`. This means that now the value of the identifier `name` is "defined" to be the value `value`, hence the name. Will overwrite any existing binding to `name`.

### `dowhile` (loop with at least one iteration)

Identical to `while`, but will execute the body callable before checking the condition, which results in at least one call to the body.

### `dup`

**Arguments** < elmt: Value

**Return value** < elmt < elmt

Duplicates the topmost element on the stack.

### `function` (function definition operator)

**Arguments** < code: CodeBlock < argcount: Integer

Creates a function with `argcount` arguments. Usually, it is then `def`'d or `globaldef`'d with a name.

### `globaldef` (global definition operator)

The same as `def`, but always defines into the GNT (or NNT, if it exists, which will hide the GNT as always).

### `if` (conditional execution operator)

**Arguments** < to execute: Callable < condition: Boolean

Executes the callable if `condition` is true.

### `ifelse` (conditional execution operator with alternative)

**Arguments** < to execute: Callable < condition: Boolean < to execute otherwise: Callable

Executes the first callable if `condition` is true. Otherwise, executes the second callable.

### `input` (string input function)

**Return value** < the token read from stdin: String

Reads one word, i.e. everything in the standard input up to the first (Unicode) whitespace character, without trailing or leading whitespace characters.

### `inputln` (line string input function)

**Return value** < the line read from stdin without line terminator(s): String

Reads one line (any combination of line separators end one line) from standard input.

### `pop` (stack remove operator)

**Arguments** < any

Removes the topmost element from the stack and discards it.

### `swap` (stack exchange operator)

**Arguments** < x < y

**Return value** < y < x

Exchanges the position of the two top-most elements on the stack.

### `switch` (multi-ifelse conditional execution operator)

**Arguments** < "`switch::`" (Identifier) < ( case body: Callable < case condition: Callable ) * any number of times < default body: Callable

Compact alternative to nested `ifelse`'s. The behavior if this Method is as follows:

The default body, the element last on the stack, is stored for later use. Then, the entire stack is traversed two elements at a time. If the first element is the identifier "`switch::`", the beginning/end of the switch has been reached; this special identifier serves as a sort of label to delineate the statement from the other, likely important stuff on the stack. As no case has been executed yet, the default body is executed.

If, however, the first element is a Callable, it is executed and the algorithm expects a Boolean value to be situated on top of the stack afterward. If this Boolean is true, the second element, the corresponding case body, is executed. Otherwise, the search continues.

After any body was executed, the stack has all elements up to the switch:: label removed, meaning that the bodies cannot store values onto the stack, but should use `def`s to save them to the NT.

### `use` (import module)

**Arguments** < module name: String

This PT is part of the module system, documented [here](Module-System). It executes modules and imports their exported definitions into a module namespace.

### `while` (loop function)

**Arguments** < body: Callable < condition: Callable

For every iteration of executing the body, executes the condition callable, which should place a Boolean value onto the stack. If the boolean value is true, the body will be executed once and the cycle repeats, if it is false, the loop will end.

### `write` (output function)

**Arguments** < output: String

Writes the argument to standard output.

### `writeln` (output function w/ line break)

**Arguments** < output: String

Writes the argument to standard output and terminates the line.
