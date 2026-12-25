This project has been created as part of the 42 curriculum by amergen.

## Description

**Libft** is the first core project of the 42 curriculum (subject v19.3). Its goal is to build a personal, reusable static C library (`libft.a`) from scratch, reimplementing essential functions from the standard C library (`libc`), additional string and file-descriptor utilities, and singly linked-list operations.

All functions adhere to the 42 Norm (verified with `norminette 3.3.59`), compile cleanly with `cc -Wall -Wextra -Werror`, avoid global variables and forbidden constructs, and handle edge cases such as overlapping memory, `INT_MIN`, zero-size allocations, and allocation-failure cleanup without memory leaks.

## Instructions

### Compilation

Run `make` at the repository root to compile all 43 mandatory source files into `libft.a`:

```sh
make
```

### Makefile Targets

| Target | Action |
| :--- | :--- |
| `make` / `make all` | Compiles all `.c` files into `.o` files and archives them into `libft.a` using `ar rcs`. |
| `make clean` | Removes all generated `.o` object files. |
| `make fclean` | Runs `clean` and removes `libft.a`. |
| `make re` | Runs `fclean` followed by `all`. |

### Usage

Include `libft.h` in your C source files and link against `libft.a`:

```sh
cc -Wall -Wextra -Werror main.c libft.a -I. -o program
```

### Norminette Check

```sh
norminette *.c *.h
```

## Library Overview

### Part 1 — Libc Functions (23)

- **Character classification & case conversion**: `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`
- **Memory manipulation & comparison**: `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`
- **String inspection, copying & search**: `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`
- **Conversion & heap allocation**: `ft_atoi`, `ft_calloc`, `ft_strdup`

### Part 2 — Additional Functions (11)

- **Allocated string builders & splitters**: `ft_substr`, `ft_strjoin`, `ft_strtrim`, `ft_split`, `ft_itoa`
- **Functional string iteration**: `ft_strmapi`, `ft_striteri`
- **File descriptor output**: `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`

### Part 3 — Linked Lists (9)

Uses the mandatory `t_list` structure defined in `libft.h`:

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

- **Creation & insertion**: `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`
- **Inspection**: `ft_lstsize`, `ft_lstlast`
- **Deletion & cleanup**: `ft_lstdelone`, `ft_lstclear`
- **Iteration & transformation**: `ft_lstiter`, `ft_lstmap`

## Resources

- **Official 42 Documentation**: Libft v19.3 subject PDF and 42 Norm v4 / `norminette` guidelines.
- **Linux Manual Pages (`man 3`)**: Reference specifications for standard `libc` functions (`isalpha`, `memmove`, `strlcpy`, `strlcat`, `strnstr`, `atoi`, `calloc`, `strdup`, etc.).
- **GCC Sanitizers**: AddressSanitizer (`-fsanitize=address`) and UndefinedBehaviorSanitizer (`-fsanitize=undefined`) used for memory-safety and undefined-behavior verification.

### AI Usage

AI tools were used for:

- **Research**: explaining technical terms and specific C behaviours, with usage examples of the original `libc` functions.
- **Planning**: preparing the project roadmap.
- **Implementation**: helping draft the functions, `libft.h` and `Makefile`
- **Testing**: generating edge-case, sanitizer and allocation-failure tests, and checking the result against the subject and `norminette`.
- **Documentation**: drafting `README.md`.
