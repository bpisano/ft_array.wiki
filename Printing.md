# Functions
```c
void
ar_print(t_array array, char *format);
```
### Description
Print a `t_array` with a custom format.
### Formats
`ar_print` use the same format as printf. You can use it like : 
```c
t_array my_array;

ar_init_values(&my_array, 2, "Hello ", "World");
ar_print(my_array, "%s"); // "Hello World"
```