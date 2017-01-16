# Base Types
Inherited from erlang

* Integers
* Floats
* Atoms, similar to symbols in Ruby, CamelCase assumed as atom, `null` is atom
* Binaries, exposed in Elixir
 * Strings are just binaries in elixir
* Maps, basically multidimensional array
* Tuples, same as in Python
* Lists, also similar to arrays
 * head/tail pairs
 * Immutable for memory efficient, but prepending is slow so use append
 * Inserting elements can be slow
 * Reading the entire list can be slow
* Character list
* Functions

Use `is_type(value)` to see what's up. 

# High Level Types

* Keyword List, also looks like a map...
* Structs, just a map with a struct key
* Range, collection of numbers between min and max
* Regex