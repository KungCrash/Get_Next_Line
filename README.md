*This project has been created as part of the 42 curriculum by moabusha.*

## Description

`get_next_line` is a C function that reads and returns one line at a time from a file descriptor, keeping any leftover characters across calls until EOF or an error occurs.

## Instructions

Place `get_next_line.h`, `get_next_line.c`, and `get_next_line_utils.c` at the root of the repository and compile them with your test `main.c` using `-Wall -Wextra -Werror` and an optional `-D BUFFER_SIZE=<n>` flag (defaults to `42`):

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o gnl_test
```

```bash
cc -Wall -Wextra -Werror main.c get_next_line.c get_next_line_utils.c -o gnl_test
```

## Algorithm & Technical Choices

Each call to `get_next_line` reads chunks of `BUFFER_SIZE` bytes using `read()` and appends each chunk as a node in a singly linked list (`t_node`), tracked with both a head (`stash`) and a `tail` pointer. Reading stops once a `\n` is found in the latest chunk or `read()` hits EOF (`0`). `extract_line` allocates and returns the line up to and including `\n` (or up to EOF if there is no trailing newline), and `trim_stash` keeps only any unread characters after `\n` in a fresh node while freeing the old list.

Using a linked list with a `tail` pointer avoids repeated full-string reallocations and copies on every `read()` chunk, while `tail` lets new nodes append in `O(1)` time without walking the list from the start each read.

## Resources

* **Man pages:** `man 2 read`, `man 3 malloc`, `man 3 free`, `man 2 open`
* **42 Subject:** *Get Next Line* project specification (v14.3) and 42 Norm documentation
* **AI Usage:** Used as a learning tutor to define unfamiliar C/42 terms and explain concepts step by step.