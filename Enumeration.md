# enum

Enumerated data types defines a set of named values.

****Syntax**** : `enum enum_base_type(optional) { <enum_name_declaration> = constant_expr(optional)...} <enum_type_identifier>;`

* An enumerated type is stored as type ‘int’ unless specified as something else.
* This type automatically gives a unique value to every name in the list.
* Values default to the ‘int’ type starting at 0 and then incrementing by 1.
* If a value is not specified for a name, it gets the value of the previous name in the list incremented by 1.

---

Method | Description
-- | --
first() | returns the value of the first member of the enumeration
last() | returns the value of the last member of the enumeration
next() | returns the value of next member of the enumeration
next(N) | returns the value of next Nth member of the enumeration
prev() | returns the value of previous member of the enumeration
prev(N) | returns the value of previous Nth member of the enumeration
num() | returns the number of elements in the given enumeration
name() | returns the string representation of the given enumeration value


