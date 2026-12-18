A tuple is an ordered collection of elements in Python that is immutable, meaning its contents cannot be changed after creation.

# Creation

Tuples can be created by placing a comma-separated sequence of elements within parentheses `()`. For example:

```py-cell
my_tuple = (1, 2, 3)
print(my_tuple)
```

Printing a tuple returns its elements enclosed in parentheses.

If you want to create a tuple with a single element, you need to include a trailing comma after the element. For example:

```py-cell
single_element_tuple = (1,)
print(single_element_tuple)
```

This distinguishes a single-element tuple from a normal expression enclosed in parentheses.

# Indexing

Tuple can be indexed using square brackets `[]`, similar to lists. The index starts at 0 for the first element. For example:

```py-cell
my_tuple = (1, 2, 3)
print(my_tuple[0])  # Output: 1
print(my_tuple[1])  # Output: 2
print(my_tuple[2])  # Output: 3
```

# Immutability

Tuples are immutable, meaning each element of the tuple will always reference the same object. You cannot change, add, or remove elements from a tuple after it has been created. Attempting to do so will result in an error. For example:

```py-cell
my_tuple = (1, 2, 3)
my_tuple[0] = 4  # This will raise a TypeError
```