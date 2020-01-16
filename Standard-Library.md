# The SOF standard library (std)

This is the official collection of library functions and classes provided by the SOF system. Note that this entire page is a concept.

It is convention to name sub-namespaces separated with a dot. This has no syntactic or semantic meaning but helps to keep the namespace tree clean and unambiguous.

## How to write your own library

A library is simply a collection of related functionality, possibly implemented in a native Java class (explanation/implementation plan coming soon!). The tool `sof packlib` can pack a library by investigating the current or a given directory and combining all the found `.sof` source files into one `.soflib` file that is recognized by SOF's `use` PT.

## Namespaces in the standard library

- `std.math`: Usual mathematical operations.
- `std.io`: File input/output.