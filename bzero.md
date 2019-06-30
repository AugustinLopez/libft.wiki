# Introduction

From [The Open Group Base Specifications issue 6, 2004]( https://pubs.opengroup.org/onlinepubs/009695399/ ):

    #include <strings.h>
    void *bzero(void *s, size_t n);

+ The *bzero*() function shall place *n* zero-valued bytes in the area pointed to by *s*.
+ The *bzero*() function shall not return a value.
+ No error are defined.

# Notes

This official version of this function has been depreciated. It is no longer found in recent versions of the POSIX manual.

In this library, the following calls are equivalent:

	ft_bzero(s, n);
	ft_memset(s, 0, n);
	
Please refer to the [*memset*]( https://github.com/AugustinLopez/libft/wiki/memset )() page.

# Further reading
+ [Erasing Sensitive Data - *explicit_bzero* ]( https://www.gnu.org/software/libc/manual/html_node/Erasing-Sensitive-Data.html ) : GNU Manual.