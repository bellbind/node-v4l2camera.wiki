# `sizeof` operator

two patterns exists:

- `sizeof variable`
- `sizeof (type)`

# Pointer assignment from `void*` value is not required cast

```c
Foo* foo = malloc(sizeof (Foo));
```

# `bool`

```c
#include <stdbool.h>

bool value = true;
```

# variable declaration is not in block head

From C99, Declaration statement can mixed another type of statements.

Declared variable in `for` loop is block scope in the `for` block.

