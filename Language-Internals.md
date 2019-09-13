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
- All imported namespaces are placed in the GNT

The GNT will be discussed in further detail with its use cases.

## Scoping, the Call and Def operators

A scope is created whenever a code block or function starts. The scope is signified by a special NT on the stack, called a Scope delimiter for code blocks and a Function delimiter for functions.