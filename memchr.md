# Introduction

From [The Open Group Base Specifications issue 7, 2018]( https://pubs.opengroup.org/onlinepubs/9699919799/ ):

	#include <string.h>

	void *memchr(const void *s, int c, size_t n);
	
+ The *memchr*() function shall locate the first occurrence of *c*
(converted to an **unsigned char**) in the initial *n* bytes (each interpreted as **unsigned char**) pointed to by *s*.
+ Implementations shall behave as if they read the memory byte by byte from the beginning of the bytes pointed to by *s*
and stop at the first occurrence of *c* (if it is found in the initial *n* bytes).
+ The *memchr*() function shall return a pointer to the located byte, or a null pointer if the byte is not found.
+ No errors are defined.

# Basic implementation

A straightforward implementation of *memchr*() uses the C data type *char* to check **1 byte per iteration**.

	#include <string.h>

	void	*ft_memchr(const void *s, int c, size_t n)
	{
		unsigned char	*pc;

		pc = (unsigned char *)s;
		while (n--)
		{
			if (*pc == (unsigned char)c)
				return (pc);
			++pc;
		}
		return (NULL);
	}
	
# Improved implementation
+ It is usually possible to check ***N* bytes per iteration** without increasing the time length of the iteration.
The *N* value is [architecture-dependent]( https://en.wikipedia.org/wiki/Word_(computer_architecture) ).
+ While we can check *N* bytes per iteration, we still need to return the address of the first occurence.
+ The time length of the iteration will increase if the memory [is misaligned]( https://en.wikipedia.org/wiki/Data_structure_alignment ).
+ Optimization such as [loop unrolling]( https://en.wikipedia.org/wiki/Loop_unrolling ) are left to the compiler.

The following implementation is written for a *x64* architecture (*N* = 8) with potential memory misalignement.

	#include <string.h>
	
	void	*memchr(const void *s, int c, size_t n)
	{
		unsigned char	*pc;
		long long	*pll;
		long long	one_each_byte;
		long long	c_each_byte;
		long long	loopword;

		pc = (unsigned char *)s;
		while ((long long)pc & 0x7)
		{
			if (*pc == (unsigned char)c)
				return (pc);
			++pc;
			if (!--n)
				return (NULL);
		}
		if (n >= 8)
		{
			pll = (long long *)pc;
			one_each_byte = 0x0101010101010101L;
			c_each_byte = c | (c << 8);
			c_each_byte |= c_each_byte << 16;
			c_each_byte |= c_each_byte << 32;
			while (*n >= 8)
			{
				loopword = *pll ^ c_each_byte;
				if (((loopword - one_each_byte) & ~loopword) & (one_each_byte << 7))
					break ;
				pll++;
				*n -= 8;
			}
			pc = (unsigned char *)pll;
		}
		while (n--)
		{
			if (*pc == (unsigned char)c)
				return (pc);
			++pc;
		}
		return (NULL);
	}
	
# Speed tests comparison

+ Result are a percentage of the performance against a glibc memchr [*ldd (Ubuntu GLIBC 2.27-3ubuntu1) 2.27*].
+ Compiler is *gcc* [*(Ubuntu 7.3.0-27ubuntu1~18.04) 7.3.0*].
+ Test runtime is 5 seconds for each size. See code below.
+ With the *-O3* flag, gcc may replace some of our implementation with its own. Using the *-fno-builtin* flag prevents this behavior.

### Basic implementation

| Size\flag 	|   -O3 -fno-builtin   	|    -O2    	|  -Os  |   (none)  	|
|-----------	|:----------------:	|:--------:	|:----:	|:--------:	|
| 1         	|        100       	|  101  	| 100 	|   99  	|
| 10        	|        99        	|  101  	| 100 	|   99  	|
| 100       	|        96        	|   96  	|  95 	|   87   	|
| 1K        	|        80        	|   81  	|  74 	|   40   	|
| 10K       	|        32        	|   32  	|  24 	|    7   	|
| 100K      	|        9       	|   9  		|  6 	|    1   	|
| 1M        	|        8        	|   9  		|  6 	|    1   	|


### Improved implementation

| Size\flag 	|   -O3 -fno-builtin   	|  -O2  | -Os   |   (none)  	|
|-----------	|:----------------:	|:---:	|:---:	|:------:	|
| 1         	|        104       	| 99 	| 101 	|   99  	|
| 10        	|        101       	| 100 	| 101 	|   99   	|
| 100       	|        100       	| 99 	|  99	|   97   	|
| 1K        	|        93       	|  92 	|  92 	|   77   	|
| 10K       	|        61      	|  61 	|  62 	|   28   	|
| 100K      	|        25       	|  25 	|  26 	|   7   	|
| 1M        	|        26        	|  26 	|  27	|   7   	|

### Test function

	# include <stdio.h>
	# include <time.h>
	# include <string.h>
	# include <stdlib.h>
	# include <libft.h>

	void	memchr_speed_test(int len, int second, char *buff,
							void *(mem)(const void *, int, size_t))
	{
		clock_t			chrono;
		clock_t			start;
		size_t			i;
	
		chrono = 0;
		i = 0;
		memset(buff, 0, len);
		buff[len - 1] = 1;
		start = clock();
		while (chrono < second * CLOCKS_PER_SEC)
		{
			mem(buff, 1, len);
			i++;
			chrono = clock() - start;
		}
		printf("%zu\n", i);
	}

# Other implementations
+ [MUSL libc memchr]( http://git.musl-libc.org/cgit/musl/tree/src/string/memchr.c )
+ [GNU libc memchr]( https://github.com/lattera/glibc/blob/master/string/memchr.c )

# Further Reading
+ [std::find() and memchr() Optimizations]( https://gms.tf/stdfind-and-memchr-optimizations.html ) : Georg Sauthoff, September 2016.