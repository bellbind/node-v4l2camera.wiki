# `auto` variable

Almost all declared statement can use only `auto name = ...`.

- `auto i = 0;`: type of `i` is signed int. warning occurred comparing to unsigned

# anonymous function

```c++
int outer1 = ...;
int outer2 = ...;
// capture outer1 as value and outer2 as reference
auto func = [outer, &outer2](int arg1, void* arg2) -> void {

};
// type of  func is "void (*func)(int, void*)"
```

# 4 type cast

- `const_cast<t>(v)`: remove `const` from `const t v`
- `dynamic_cast<t>(v)`: object down cast (runtime cast)
- `static_cast<t>(v)`: C down cast (compile time cast). o = static_cast<t>(v) => t o = v
    - from `void*` to other pointers, use `static_cast`
- `reinterpret_cast<t>(v)`: force cast as data fragment
