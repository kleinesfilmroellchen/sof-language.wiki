This page serves as a basic tutorial for users that have some experience programming in common paradigms (imperative/OOP, functional). Users who have no programming background have to wait until I create a ground-up programming tutorial with SOF (which, really, isn't a great idea. Learn a useful language first.)

## Basics

SOF is an interpreted language. Use the installation steps described in the [Readme](https://github.com/kleinesfilmroellchen/sof-language/blob/master/README.md) to install SOF and launch the REPL interpreter. Note that the results of programs you typed in might not be visible; they are probably placed on the stack. This is different to a lot of REPL interpreters (such as Python or JavaShell), which print the result of the last expression, whether you put in a `println` or not. I recommend typing along with this tutorial and modifying the examples in your own creative ways to learn more about things are done in SOF. All example code shows the input and output of the interpreter, where `>>>` is a user input line, `...` is a input continuation line and `!!!` is an error information starting line.

Let's get the [Hello World](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) out of the way:

```sof
>>> "Hello, world!" writeln
Hello, world!
```

This introduces both string literals (double quotes, escape sequences coming soon!) as well as the most basic I/O command: `writeln`, which takes a string and prints it to standard output, ending the line. Most languages call this command `println`, a leftover term from when such a command would actually instruct a printer to print the text on paper. But I'm getting off track here.

You may have noticed something weird here. Don't believe me? Let's try some arithmetic:

```sof
>>> 3 12 + writeln
15
>>> 26 18 * writeln
468
>>> 378 9 / writeln
42
>>> 1 2 + 3 + writeln
6
```

You can see that the first line clearly computes 3 + 12, but why is the operator (`+`, addition) after the numbers it operates on (`3` and `12`)? The reason is that the stack-based nature of SOF causes it to have postscript notation: all the operations come after the operands they operate on. Most famously, the document description language PostScript by Adove uses this operation method, and - surprise, surprise - it works off a stack as well.

Each operation or function will take a different number of arguments that come before it. As we saw, `writeln` only takes one argument: the thing to be printed, while `+` takes two arguments: the two numbers to be added. The same goes for the other arithmetic operations, including `-` not shown here.

With this new knowledge, take a look at the last line. Where is the second operand to the second `+` instruction? The `3` is one of them, but the other seems to be missing. Except, of course, it doesn't.

Any operation that occurs in SOF ever only has the Stack to work with. This means that not only do literals place their values onto the stack, but operations place their result back onto the stack. When the interpreter sees the first `+`, it retrieves the top two elements on the stack, which in this case happen to be the numbers `1` and `2` put there by the literals, and computes their sum. The result, 3, is placed back onto the stack, which can be imagined as shortening the code to `3 3 +`. The second `+` doesn't even know where its numbers come from - they may be from a user input function, they may be literals, they may be the result of an operation or they may be a duplication of another value (which, in this case, is quite possible). As long as they are both numbers, the `+` sums them and places that value onto the stack, ready for use in the next computation (which happens to be `writeln`).

## What is a stack?

This section will shortly explain the notion of a stack as used in computer science. Feel free to skip it if you know about stacks and the LIFO principle.

A stack, in computer science, is just like a stack in the real world. Imagine a stack of books:

```
----------
|  book  |
----------
 |  book  |
 ----------
|  book  |
----------
|  book  |
----------
```

These books are heavy - you cannot lift more than one at a time. And because they are placed on top of each other, you can only access the topmost one. For these reasons, you can only do one of two basic things: put another book onto the stack or remove one book from the stack, making the book below that the new topmost book. (Technically, you could also count looking at the topmost book as a basic operation). These operations are called **push** and **pop** (and peek), respectively.

The same thing goes for stacks in computer science, but now the books are stored in electronic memory and the books are data: in the case of SOF numbers, strings, commands, code etc. You will often see a stack being referred to as a LIFO queue, which stands for "last in - first out", i.e. the last element that went into the "queue" (on top of the stack) is the first element that will be retrieved back with a pop operation.

## Advanced stacking

Here are some cool things to do with a stack:

```sof
>>> "world" dup writeln writeln
world
world
```

The `dup` operator, short for duplicate, creates an identical copy of anything on the stack.

```sof
>>> 6 7 8 pop writeln
7
```

The `pop` operator does exactly what it says: it discards a value from the stack. In this case, this makes the 7 the topmost element of the stack, which is then printed.

```sof
>>> 4 5 swap writeln
4
```

The `swap` operator swaps the topmost two elements of the stack.

## Naming things

Right now, we are only using the stack for storing things. We can duplicate, remove and operate on these values, but if we need lower values that were put on the stack previously, we are going to run into some issues quickly. For this reason, we can use the mighty `def` operator:

```sof
>>> 3 x def
>>> # do some stuff here
>>> x . writeln
3
```

`def` is short for "define". In this case it defines that the name `x` should represent the number value `3`. Nothing fancy happens, but in the background, SOF created what is essentially a variable of name "x" and given it the value of the number 3. We can now go off and do something else (also note the use of basic `# comments`) and come back later to retrieve x's value. This is done by giving the "variable"'s name followed by a `.` . That little dot, the Call operator, is incredibly powerful (and powers, like, everything in SOF at all), but let's not get ahead of ourselves. Here, it is just used to retrieve the value associated with a name. Also, from now on, we will use the proper SOF terminology and call this simple `x` an Identifier. It doesn't do anything on its own, it is just a piece of data that can be used to identify (hence the name) variables and other named things.

## Making decisions

You are probably already waiting for conditional execution and all that turing-complete stuff. Here it is:

```sof
>>> { "That number is small" writeln } 4 1000 < { "That number is large" writeln } ifelse         
That number is small
>>> { "That number is small" writeln } 2000 1000 < { "That number is large" writeln } ifelse 
That number is large
```

There are a bunch of things here that need discussion. The braces delimit code blocks, which are a way of grouping instructions (in this case, two simple output writes) to be executed later. More on them in a bit. The `<` is a basic comparison operator, a less than operator that needs two numbers and returns a boolean (true/false) according to the comparison result. Finally, the `ifelse` is an operation that takes in two executable things, in this case the code blocks, and executes them based on the boolean result that lies in between them: if it is true (if the number is smaller than 1000), it executes the first block, if it is false (greater 1000), it executes the second block. A simple if would omit the alternative block and just execute the first block if the condition was true:

```sof
>>> { "Primary school completed!" writeln } 2 1 > if
Primary school completed!
>>> { "Primary school completed!" writeln } 2 4 > if
>>>
```

## Errors

Up until now, we have only written simple programs that do not crash, because they conform to SOF's syntax and other rules. But let's say you screwed up while typing a string and forgot the closing quote:

```sof
>>> "a string
... 
!!! Syntax Error in line 1 at index 1:
 "a string
  ^
    No closing '"' for string literal.
```

The first thing that will happen when you try this is that a line with three dots will appear. This is because SOF found the error, but many errors can be corrected on the next line, so it gives you another chance. This error, however, is not resolvable: Ending the continuation line with another press of the enter key will make SOF scream at you. But in a good way.

First, there is the !!! bit, which signals an error. Then, the name of the Error is given. The [Errors section](https://github.com/kleinesfilmroellchen/sof-language/wiki/Reference#errors) in the reference has information on all errors, but the most common ones are Syntax, your code is sh\*t, and Type, your data is sh\*t. After the error type comes the information on where the error occurred (possibly incorrect) as well as the segment of code where the error occurred combined with a pointer to the exact character (mostly correct, no guarantees). This helps you find the place of mishap. Finally, there is some additional information on what went wrong: in this case, no closing quote for the string literal was found, which is exactly the error. Note that as with every language, the false behavior might be somewhere else, but wasn't detected due to legal SOF behavior. For example, you might be passing a wrong parameter to a function, which will only be detected when some operation tries to act on that parameter and finds it to be of a wrong type.

## It's a bird! It's a plane! No wait - It's a function!

Functions are essentially code blocks on steroids. They can't do anything more or less, they are just safer and more convenient. To create a function, this pattern is generally used:

```sof
# create the function
{ 3 + return } 1 function addThree globaldef
# and call it
1 addThree : writeln # 4
```

The important bit is the primitive token (keyword) `function`. It takes in a piece of executable SOF code, a "Callable", as well as an argument count, which is 1 in this case. The code for the function here is a simple code block, the only way you can specify a Callable literally. Code block data behaves like any other data, it lives on the stack and can be assigned a name. Its superpower is *delayed execution*, that is, the SOF instructions you place inside it are not executed immediately, they are stored, to be run later. In this case, unlike the `if` and `ifelse` commands you saw earlier, we don't even use the stored code directly, instead, we use it as the logic of a newly created function. But the function itself is also just a Callable, some data, now sitting on the stack. To use it repeatedly from anywhere, we must `def` it like any other variable and give it a name. We use the `globaldef` in this case, which will always `def` globally (duh) (Python programmers: compare this to the `global` keyword). This pattern is SOF convention and allows you to define functions globally even inside other functions and classes.

We can now call the function, like we called the variables beforehand. But behold! This time around, we don't simply retrieve the Identifier's "value" with `.`. That would be the function itself again, which we want to call! For this reason, the double-call operator `:` exists. It simply executes two calls, the first time retrieving the function, the second time executing it. It is both more performant and more compact than `. .`, but identical in function.

Now, what happens when we call the function? If you know any programming language, you know that functions (or methods, procedures, lambdas or whatever they're called) can recieve one or more arguments. SOF, of course, is no different. If you know hardware/assembly-level programming, this may sound familiar: Arguments to an SOF function are expected to be on the stack. The function definition specifies the number of arguments, and SOF places a "stack protector" under all of a function's arguments. This means that a function's body cannot change anything that is on the stack, except for its arguments, of course. Also, anything that is on the stack when the function exits will be deleted, up to this "stack protector". Think of the stack protector as a specially-marked return address in assembler. The function cannot mess with the caller's stack and cannot clobber it. You can absolutely be sure how many elements from the stack are consumed, according to the function's argument count.

The code block looks familiar, but it now uses the new-fangled operation `return`. This will break out of the function body instantly and return the topmost value on the stack from the function. Alternatively, you can use the `return:nothing` PT, which will end the function without returning anything. This is the default behavior when the function's end is reached without a `return`. The return value is placed onto the stack, obviously. In the example we use it as an argument to `writeln`.