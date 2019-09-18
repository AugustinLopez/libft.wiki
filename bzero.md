# Introduction

From [The Open Group Base Specifications issue 6, 2004]( https://pubs.opengroup.org/onlinepubs/009695399/ ):

    #include <strings.h>
    void bzero(void *s, size_t n);

+ The *bzero*() function shall place *n* zero-valued bytes in the area pointed to by *s*.
+ The *bzero*() function shall not return a value.
+ No error are defined.
+ **Legacy function**

# Notes

The official version of this function has been deprecated. It is not part of the ISO standard, and it is no longer found in recent versions of the POSIX manual.

The following calls are equivalent:

	bzero(s, n);
	memset(s, 0, n);
	
Please refer to the [*memset*]( https://github.com/AugustinLopez/libft/wiki/memset )() page.

# Further reading
+ [Erasing Sensitive Data - *explicit_bzero* ]( https://www.gnu.org/software/libc/manual/html_node/Erasing-Sensitive-Data.html ) : GNU Manual.