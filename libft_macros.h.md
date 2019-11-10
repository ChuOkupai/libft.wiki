### Description

Provides useful macros.

### Macros
```c
#define ABS(x) (((x) < 0) ? -(x) : (x))
```
Returns the absolute value of an integer.

Not compatible with floating point datatypes.

```c
#define MAX(x, y) (((x) > (y)) ? (x) : (y))
```
Returns the maximum between x and y.

```c
#define MAX(x, y) (((x) > (y)) ? (x) : (y))
```
Returns the maximum between x and y.

```c
#define MIN(x, y) (((x) < (y)) ? (x) : (y))
```
Returns the minimum between x and y.

### ANSI Escapes codes
```c
#define _ANSI_CATRGB(T, R, G, B) "\x1b["#T";2;"#R";"#G";"#B"m"
```
Utility macro.

Do not use.

```c
#define ANSI_BRGB(R, G, B) _ANSI_CATRGB(48, R, G, B)
```
Changes the background text color.

```c
#define ANSI_FRGB(R, G, B) _ANSI_CATRGB(38, R, G, B)
```
Changes the foreground text color.

```c
#define ANSI_RESET() "\x1b[0m"
```
Reset every text options.