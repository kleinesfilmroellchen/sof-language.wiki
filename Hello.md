# Welcome to the SOF Programming Language wiki!

While the README is comprehensive on basic concepts and a good starting point for interested people (like you), this wiki shall provide the most thorough information on SOF, including a full language description/specification and a from-scratch tutorial (no programming knowledge required).

This wiki, like all of SOF, is a Work In Progress (WIP).

### Basic language internal terms:

- **PT**: Primitive token. A special token that has the syntax of an identifier (i.e. if it wasn't special, it would be treated as an identifier) but executes a special operation that (for the most part) cannot be accomplished by other means.
- **Nametable**: A key-value mapping structure (compare to Java's & JavaScript's `Map`, python's `dict`) that is the second most important data structure of SOF internally after the Stack. All Nametables live on the Stack.