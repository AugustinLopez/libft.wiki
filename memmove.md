# Introduction

From [The Open Group Base Specifications issue 7, 2018]( https://pubs.opengroup.org/onlinepubs/9699919799/ ):

    #include <string.h>

	void *memmove(void *s1, const void *s2, size_t n);

+ The *memmove*() function shall copy *n* bytes from the object pointed to by *s2* into the object pointed to by *s1*.
+ Copying takes place **as if** the n bytes from the object pointed to by *s2* are first copied into a temporary array of *n* bytes 
that does not overlap the objects pointed to by s1 and s2, 
and then the *n* bytes from the temporary array are copied into the object pointed to by *s1*.
+ The *memmove*() function shall return *s1*; no return value is reserved to indicate an error.
+ No errors are defined.

# Implementation

In order to prevent memory overlap issues, those implementations perform the following actions:
+ If *s1* and *s2* are the same, no action needs to be taken.
+ If the value of the pointer *s2* is greater than the value of the pointer *s1*, the function copies from start to end.
This is the same behavior as our implementation of the [*memcpy*()]( 
 https://github.com/AugustinLopez/libft/wiki/memcpy ) function.
+ Otherwise, the function copies from end to start.

Those actions removes any need for a temporary array.

## Basic implementation

	#include <string.h>
	#include "libft.h"

	void	*ft_memmove(void *s1, const void *s2, size_t n)
	{
		char	*cs1;
		char	*cs2;

		cs1 = (char *)s1;
		cs2 = (char *)s2;
		if (cs1 < cs2)
			return (ft_memcpy(s1, s2, n));
		else if (cs1 > cs2)
			while (n--)
				cs1[len] = cs2[len];
		return (s1);
	}

## Improved implementation

	#include <string.h>
	#include "libft.h"

	void	*ft_memmove(void *s1, const void *s2, size_t n)
	{
		char		*cs1;
		char		*cs2;
		long long	*lls1;
		long long	*lls2;

		if (cs1 < cs2)
			return (ft_memcpy(dst, src, len));
		if (!len || s1 == s2)
			return (s1);
		cs1 = (char *)s1 + n - 1;
		cs2 = (char *)s2 + n - 1;
		// cs1 & cs2 must have the same alignment.
		if ((n >= 15) && (((long long)cs1 & 0x7) == ((long long)cs2 & 0x7)))
		{
			// alignment loop.
			while (((long long)cs1 & 0x7))
			{
				*cs1-- = *cs2--;
				--n;
			}
			*cs1 = *cs2;
			// buffer overread here if the n value is too low.
			lls1 = (long long *)cs1 - 1;
			lls2 = (long long *)cs2 - 1;
			while (n >= 8)
			{
				*lls1-- = *lls2--;
				n -= 8;
			}
			if (n)
			{
				cs1 = (char *)lls1 - 1;
				cs2 = (char *)lls2 - 1;
			}		
		}
		while (n--)
			*cs1-- = *cs2--;
		return (s1);
	}


# Other implementations
+ [MUSL libc memmove]( http://git.musl-libc.org/cgit/musl/tree/src/string/memmove.c )
+ [GNU libc memmove]( https://github.com/lattera/glibc/blob/master/string/memmove.c )