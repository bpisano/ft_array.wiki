# Functions
```c
int
ar_append(t_array array, void *value);
```
### Description
Append **value** at the end of **array**. If **value** is NULL, nothing is added.

### Return
Return 1 if the data have been added properly. Else 0.

------
```c
int
ar_append_values(t_array *array, size_t n, ...);
```
### Description
Append **values** at the end of **array**.

### Return
Return 1 if data have been added properly. Else 0.