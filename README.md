# Sorting Algorithms

![Visual comparison of Merge Sort, Counting Sort, and Radix Sort](sorting-strategies.svg)

Java assignment code covering Merge Sort, Radix Sort, and Counting Sort.

## Source files

- `OrdenamentoA1.java`
- `OrdenamentoA2.java`

Install a JDK, then compile and run the relevant class. Check the source file's class and package declarations for the exact command.

## Algorithm takeaways

- **Merge Sort** provides predictable (O(n \log n)) comparison sorting and is stable when implemented accordingly, at the cost of auxiliary memory.
- **Counting Sort** can run in (O(n+k)) when keys are integers in a manageable range; it is not comparison-based and can waste memory when the range is large.
- **Radix Sort** processes keys by digit or position and can be linear in the number of items for fixed-width keys, but depends on a suitable stable sub-sort and key representation.

These are general algorithmic properties, not benchmark results for these Java files. The repository is an educational example, not a production sorting library.