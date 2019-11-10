### Description

Provides diverses utility functions.

### Include
stddef.h

### Functions

```c
int ft_atoi(const char *str)
```
Converts the string to its integer representation in base 10.

```c
int ft_atoi_base(char const *str, char const *base)
```
Converts the string to its integer representation using a base.

```c
char *ft_itoa(int n)
```
Converts an int to a string, and returns a pointer to it.

The pointer must be free.

```c
char *ft_itoa_base(int n, int base)
```
Converts an int to a string in a base between 2 and 16, and returns a pointer to it.

The pointer must be free.