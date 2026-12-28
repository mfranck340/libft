# Libft

Libft is a static C library I built as part of the 42 curriculum. It reimplements common C library routines and adds utilities for string processing, file descriptor output, and singly linked lists.

The project covers pointer arithmetic, dynamic memory allocation, callback functions, and building a reusable static library with Make.

## What's inside

| Area | Capabilities | Example functions |
| --- | --- | --- |
| Memory | Allocate, initialize, copy, move, and compare byte buffers | `ft_calloc`, `ft_memcpy`, `ft_memmove` |
| Strings | Search, copy, split, trim, and join strings | `ft_strnstr`, `ft_strlcpy`, `ft_split`, `ft_strtrim`, `ft_strjoin` |
| Characters and conversion | Classify characters, change case, and convert between strings and integers | `ft_isalpha`, `ft_toupper`, `ft_atoi`, `ft_itoa` |
| File descriptor output | Write characters, strings, and integers to a file descriptor | `ft_putchar_fd`, `ft_putendl_fd`, `ft_putnbr_fd` |
| Singly linked lists (bonus) | Create, append, iterate over, map, and clear lists | `ft_lstnew`, `ft_lstadd_back`, `ft_lstiter`, `ft_lstmap`, `ft_lstclear` |

## Build

Use a POSIX environment with a C compiler (`cc`), `make`, and `ar`. Build the core library from the repository root.

```sh
make -C files
```

To include the bonus linked list functions, run `make -C files bonus`. Both targets produce `files/libft.a`. The public API is declared in [files/libft.h](files/libft.h).

## Usage

Save this example as `example.c` in the repository root. It joins two strings, prints the result, and frees the allocated memory.

```c
#include "libft.h"
#include <stdlib.h>
#include <unistd.h>

int main(void)
{
    char *message = ft_strjoin("Hello, ", "Libft!");

    if (message == NULL)
        return EXIT_FAILURE;
    ft_putendl_fd(message, STDOUT_FILENO);
    free(message);
    return EXIT_SUCCESS;
}
```

```sh
cc -Wall -Wextra -Werror -I files example.c files/libft.a -o example
./example
```

The program prints `Hello, Libft!`.

## Project brief

[42 Libft assignment (Spanish PDF)](es.subject.pdf)
