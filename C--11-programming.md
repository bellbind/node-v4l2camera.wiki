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
