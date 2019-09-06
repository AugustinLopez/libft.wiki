# Introduction

The version implemented in this libft present the following prototype. It is not the one from the [libft PDF subject]( https://github.com/AugustinLopez/libft/blob/master/rcs/libft.pdf ):

    #include "libft.h"

    ssize_t ft_putchar_fd(unsigned int c, int fd);

- The *ft_putchar_fd*() function shall outputs the unicode character *c* to the file descriptor *fd* in UTF-8 format.
- Upon successful completion, *ft_putchar_fd*() shall return the number of bytes actually written to the file associated with *fd*. This number shall be between 0 and 4 bytes. Otherwise, -1 shall be returned and *errno* set to indicate the error.

The following calls are equivalent.

	ft_putchar(c);
	ft_putchar_fd(c, STDOUT_FILENO);

# Note

Beside the different prototype, this implementation introduces several non-requested behaviors:

- **The return value of *write*() is returned.**
- **If *c* is an unicode code point (instead of an ASCII character), the character is written in UTF-8**

# Further Reading
- [UTF-8 Char Table]( https://www.utf8-chartable.de/unicode-utf8-table.pl )
- [POSIX write]( https://pubs.opengroup.org/onlinepubs/009695399/functions/write.html )