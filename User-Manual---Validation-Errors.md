# Validation Errors

Here are the possible validation errors and how are they tested:

- **Name is required** - If name field is empty.
- **Name must be alphanumeric** - Name must be accepted by the `/^[a-zA-Z0-9_<>]+$/` regex:
    - Lowercase letters,
    - Uppercase letters,
    - Digits,
    - Underscore,
    - Less-than and greater-than symbols (angle brackets).
- **Offset must be numeric** - The value must be a number.
- **Operation cannot be both static and abstract**
- **Properties "unique" and "ordered" requires multiplicity to be set**
- **Relationship endpoint is unconnected** - If the endpoint is not connected to a node.
- **The two endpoints are connected to the same node** 
- **Type must be alphanumeric** - Type must be accepted by the `/^[a-zA-Z0-9_<>[\]|,.]+$/` regex: 
    - Lowercase letters,
    - Uppercase letters,
    - Digits,
    - Underscore,
    - Less-than and greater-than symbols (angle brackets),
    - Square brackets,
    - Pipe (`|`),
    - Comma,
    - Period.
- **Value cannot contain only whitespace characters** - If the value only contains a space for example.