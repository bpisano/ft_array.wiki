# Functions
```c
int
ar_remove_at(t_array *array, size_t n);
```
### Description
Remove the **n**th element of **array**. If n is greater than **array** count, nothing is removed.
### Returns
Return 1 if the element have been removed properly. Else 0.

------
```c
int
ar_remove_first(t_array *array);
```
### Description
Remove the first element of **array**. If **array** is empty, nothing is removed.
### Returns
Return 1 if the element have been removed properly. Else 0.

------
```c
int
ar_remove_last(t_array *array);
```
### Description
Remove the last element of **array**. If **array** is empty, nothing is removed.
### Returns
Return 1 if the element have been removed properly. Else 0.