# How does SOF actually work?

This page shall describe the way that SOF works internally, while staying language-independent, as to accomodate other implementations of SOF compilers and interpreters. Nevertheless, Examples of the reference Java implementation shall be given, as it currently is the only existing implementation of SOF.

## Data Structures

SOF is a pure stack-based language. That means: All data always resides on the Stack, a linear unit of memory cells that contain data. Although we know a stack as being only LIFO and having one single visible element (the top, head or first element of the stack), in practice the SOF stack should be a **Deque**. If it wasn't, one would need two independent stacks for many operations (but both of them could be real, pure stacks).

But what is a Deque? This term, pronounced "deck", is short for "double ended queue" and describes a data structure with arbitrary access on both ends. The top of the deque is accessed with peek, pop and push, while the bottom of the deque is accessed with peekLast, popLast, pushLast. Java provides not only a Deque in its Collection framework, but also many specialized implementations, such as the currently used `ConcurrentLinkedDeque`, which is a double-linked-list implementation with threadsafety.

All data lives on the stack, this was already stated. But how does this allow for named variables, namespaces and function calling? The answer is the second most important data structure of SOF, the **Nametable**.

A Nametable is simply a list of key-value mappings (`Map` in Java and JavaScript, `dict` in python) that maps identifiers to any SOF data. Pretty simple, but this powers all of SOF. All defintions made by `def` are simply entries into nametables, the Call operator `.` simply accesses entries in nametables.

### The Global Nametable

The global nametable (GNT) is always the lowest element on the stack; when it is missing, something serious has gone wrong. The SOF programmer can never inspect, modify or remove the GNT, but it is being used all the time:

- All defintions made on a global level enter the GNT
- All imported NNTs (see below) are placed in the GNT

The GNT will be discussed in further detail with its use cases.

Similar to the GNT is the **Namespace Nametable** (NNT), which will sit just above the GNT in the file that uses it. This means that in that file, global definitions go to the NNT instead of the GNT, i.e. *the NNT "hides" the GNT and becomes the GNT* as far as the other operations are concerned. Any NNT, including the one currently "active" in the file, is also stored in the GNT normally.

## Scoping, the Call and Def operators

A scope is created whenever a code block or function starts. The scope is signified by a special NT on the stack, called a scope delimiter (SD) for code blocks and a function delimiter (FD) for functions. Their main difference data-wise is that FDs hold special information on where to return execution when the function ends. Both delimiters are called that for a reason: they cannot be taken off the stack by the program in any other way than to return from executing the current code block or function.

As FDs and SDs are NTs, this means that at any point in the program there could be many NTs on the stack at once. To figure out which NT is to be used for the call operator `.`, the following simple rule is applied: **Walk down the stack from top (last) to bottom (first). Whenever a Nametable is encountered, determine whether it contains the identifier that `.` wants to call. If so, call this identifier's value in this Nametable, if not, continue the search all the way to the NNT/GNT. If nothing is found, throw a NameError**. This ensures that definitions made in a "more local" NT are more important and hide those in a "more global" NT.

Normally, `def` operates on the **Local Nametable** (LNT), which is simply the highest NT on the stack. If however the identifier is already defined in the **Function Nametable** (FNT), `def`s are done into it. The FNT is simply the first FD obtained by walking down the stack. If no FD is found, the GNT is used. This means that code blocks can overwrite definitions outside their scope provided that the corresponding identifiers are already defined at function-level. This is another crucial difference between FDs and SDs as SDs are not considered by the FNT search; and this also makes functions different from code blocks in that **do not share any scope with their caller or surrounding scope other than the GNT always present**.

Sometimes, the user wants to define into the GNT. For this, the operator `globaldef` is provided, which exhibits the same behavior as `def` except for always defining into the GNT.