### Description

Provides a generic chained lists implementation.

### Include
stddef.h

### Struct
```c
typedef struct	s_list
{
	void			*content;
	struct s_list	*next;
}				t_list;
```

### Functions

```c
void ft_list_add(t_list **l, t_list *elem)
```
Add an element at the end of a list.

```c
t_list *ft_list_at(t_list *l, size_t index)
```
Returns the element at the given index if it exists.

```c
void ft_list_clear(t_list **l, void (*del)(void *))
```
Free a list.

The function pointer del can be NULL.

```c
t_list *ft_list_extract(t_list **l, const void *ref, int (*cmp)(const void *ref, const void *content))
```
Extracts an element from a list which matches the reference content and returns a pointer to it.

Comparison is done with cmp.

```c
t_list *ft_list_find(t_list *l, const void *ref, int (*cmp)(const void *ref, const void *content))
```
Find an element from a list which matches the reference content and returns a pointer to it.

Comparison is done with cmp.

```c
void ft_list_foreach(t_list *l, void (*f)(void *))
```
Apply a function on each content from a list.

```c
void ft_list_insert(t_list **l, t_list *elem, int (*cmp)(const void *, const void *))
```
Insert an element in a sorted list.

Comparison is done with cmp.

```c
t_list *ft_list_last(t_list *l);
```
Returns the last element if it exists.

```c
t_list *ft_list_new(void *content)
```
Creates a new element with malloc.

```c
void ft_list_pop(t_list **l, void (*del)(void *))
```
Destroy the first element from a list if it exists.

The function pointer del can be NULL.


```c
void ft_list_push(t_list **l, t_list *elem)
```
Add an element at the beginning of a list.

```c
void ft_list_remove_if(t_list **l, const void *ref, int (*cmp)(const void *ref, const void *content), void (*del)(void *));
```
Removes every elements matching the reference content from a list.

Comparison is done with cmp.

The function pointer del can be NULL.

```c
void ft_list_rev(t_list **l)
```
Reverse a list.

```c
size_t ft_list_size(t_list *l)
```
Returns the size of a list.

```c
size_t ft_list_sort(t_list *l)
```
Sort a list in _O(nlogn)_ time.

Comparison is done with cmp.