## Welcome to the SOF Programming Language documentation!

While the README is comprehensive on basic concepts and a good starting point for interested people (like you), the docs shall provide the most thorough information on SOF, including a full language description/specification and a from-scratch tutorial (no programming knowledge required).

This documentation, like all of SOF, is a Work In Progress (WIP). As much as possible, non-implemented features are marked as such. It is licensed under [GNU FDL 1.3](https://www.gnu.org/licenses/fdl-1.3).

### Basic language-internal terms:

- **PT**: Primitive token. A special token that has the syntax of an identifier (i.e. if it wasn't special, it would be treated as an identifier) but executes a special operation that (for the most part) cannot be accomplished by other means.
- **Nametable**: A key-value mapping structure (compare to Java's & JavaScript's `Map`, python's `dict`) that is the second most important data structure of SOF internally after the Stack. All Nametables live on the Stack.

### License

    Copyright (C) 2019-2021 kleines Filmröllchen.
    Permission is granted to copy, distribute and/or modify this document
    under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
    A copy of the license is included in the section entitled "GNU
    Free Documentation License".