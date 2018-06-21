# Functions
```c
int        ar_init(t_array *array, size_t size);
int        ar_init_values(t_array *array, size_t size, ...);

t_array    *ar_cpy(t_array *dst, const t_array *src);
int	   ar_append(t_array *array, ...);
int	   ar_append_values(t_array *array, size_t n, ...);
t_array	   ar_joined(t_array a1, t_array a2);

int	   ar_remove_at(t_array *array, size_t n);
int	   ar_remove_first(t_array *array);
int	   ar_remove_last(t_array *array);

size_t	   ar_count(const t_array array);
void       ar_print(t_array array, char *format);
```