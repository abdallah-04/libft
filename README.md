````markdown
# Libft
Your very first own C library

## 📖 Introduction
**Libft** is a custom implementation of essential C standard library functions, along with additional utility functions for strings, memory handling, conversions, and linked lists.
This project is part of the **42 curriculum**, designed to help students understand and reimplement standard functions, building strong foundations in C programming.

---

## 🛠️ Project Structure
The library is divided into three main parts:

### 1. Libc Functions
Reimplementations of standard C library functions with the `ft_` prefix:
- Character checks: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`
- String functions: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`
- Memory functions: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`
- Conversions: `ft_atoi`, `ft_toupper`, `ft_tolower`

### 2. Additional Functions
Extra utility functions often needed in C projects:
- Substrings: `ft_substr`
- String manipulation: `ft_strjoin`, `ft_strtrim`, `ft_split`
- Conversions: `ft_itoa`
- String mapping: `ft_strmapi`, `ft_striteri`
- File descriptor output: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

### 3. Bonus Part (Linked List Functions)
Implementation of a simple singly linked list using `t_list`:
- Creation & insertion: `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`
- Traversal & info: `ft_lstsize`, `ft_lstlast`
- Deletion & clearing: `ft_lstdelone`, `ft_lstclear`
- Iteration & mapping: `ft_lstiter`, `ft_lstmap`

---

## 📂 Files
- `libft.h` — Header file containing prototypes and structures.
- `ft_*.c` — Source files with implementations.
- `Makefile` — For compiling the library.

---

## ⚙️ Compilation
To compile the library, run:
```bash
make
````

This will generate the `libft.a` static library file.

Other useful rules:

```bash
make all     # compile everything
make clean   # remove object files
make fclean  # remove object files and libft.a
make re      # recompile everything
make bonus   # compile with bonus functions
```

---

## 🚀 Usage

You can include and link your `libft` in other C projects:

```c
#include "libft.h"

int main(void)
{
    char *s = "Hello World!";
    ft_putstr_fd(s, 1);
    return 0;
}
```

Compile with:

```bash
gcc main.c -L. -lft -I.
```

---

## 📌 Notes

* Written in C and follows the **42 Norm**.
* No global variables are allowed.
* All allocated memory must be freed properly.
* Library must compile with `-Wall -Wextra -Werror`.

---

## 🏆 Project Goals

* Reinforce understanding of C standard functions.
* Learn memory management and string manipulation in depth.
* Practice building reusable libraries.
* Gain experience with Makefiles and modular code design.

