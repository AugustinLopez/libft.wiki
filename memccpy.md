# Introduction

From [The Open Group Base Specifications issue 7, 2018]( https://pubs.opengroup.org/onlinepubs/9699919799/ ):

    #include <string.h>

    void *memccpy(void *restrict s1, const void *restrict s2, int c, size_t n);

+ The *memccpy*() function shall copy bytes from memory area *s2* into *s1*, stopping after the first occurence of byte *c* (converted to an **unsigned char**) is copied, or after *n* bytes are copied, whichever come first. If copying takes place between objects that overlap, the bheavior is undefined.
If copying takes place between objects that overlap, the behavior is undefined.
+ The *memccpy*() function shall return a pointer to the byte after the copy if *c* in *s1*, or a null pointer if *c* was not found in the first *n* bytes of *s2*.
+ No errors are defined.

# Basic implementation

A straightforward implementation of *memccpy*() uses the C data type *unsigned char* to check and copy **1 byte per iteration**.

	#include <string.h>
	
	void	*ft_memccpy(void *s1, const void *s2, int c, size_t n)
	{
		unsigned char	*sdst;
		unsigned char	*ssrc;

		sdst = (unsigned char *)s1;
		ssrc = (unsigned char *)s2;
		while (n--)
		{
			*(sdst++) = *ssrc;
			if (*(ssrc++) == (char)c)
				return (sdst);
		}
		return (0);
	}

# Improved implementation

+ It is usually possible to write **\*N* bytes per iteration** without increasing the time length of the iteration.
The *N* value is [architecture-dependent]( https://en.wikipedia.org/wiki/Word_(computer_architecture) ).
+ However, the time length of the iteration will increase if the memory [is misaligned]( https://en.wikipedia.org/wiki/Data_structure_alignment ).
+ Moreover, optimization becomes **more** complex and architecture-dependent (involving concept such as [endianness]( https://en.wikipedia.org/wiki/Endianness ) )
if the *destination* and *source* memory are not aligned between themselves.
+ Optimization such as [loop unrolling]( https://en.wikipedia.org/wiki/Loop_unrolling ) are left to the compiler.

The following implementation is written for a *x64* architecture (*N* = 8) with potential memory misalignement.
**Performances will not increase if** the *source* and the *destination* are misaligned between themselves.

	#include <string.h>

	void	*ft_memccpy(void *dst, const void *src, int c, size_t n)
	{
		unsigned char	*cdst;
		unsigned char	*csrc;
		long long		*lldst;
		long long		*llsrc;
		long long		one_each_byte;
		long long		c_each_byte;
		long long		loopword;

		cdst = (unsigned char *)dst;
		csrc = (unsigned char *)src;
		if ((n >= 8) && (((long long)dst & 0x7) == ((long long)src & 0x7)))
		{
			while ((long long)cdst & 0x7)
			{
				if ((*cdst = *csrc) == (unsigned char)c)
					return (cdst + 1);
				cdst++;
				csrc++;
				--n;
			}
			lldst = (long long *)cdst;
			llsrc = (long long *)csrc;
			one_each_byte = 0x0101010101010101L;
			c_each_byte = (unsigned char)c | ((unsigned char)c << 8);
			c_each_byte |= c_each_byte << 16;
			c_each_byte |= c_each_byte << 32;
			while (n >= 8)
			{
				loopword = *llsrc ^ c_each_byte;
				if (((loopword - one_each_byte) & ~loopword) & (one_each_byte << 7))
					break ;
				*lldst++ = *llsrc++;
				n -= 8;
			}
			cdst = (unsigned char *)lldst;
			csrc = (unsigned char *)llsrc;
		}
		while (n--)
		{
			if ((*cdst = *csrc) == (unsigned char)c)
				return (cdst + 1);
			cdst++;
			csrc++;
		}
		return (NULL);
	}

# Speed tests comparison

+ Result are a percentage of the performance against a glibc memccpy [*GNU bash, version 3.2.57(1)-release (x86_64-apple-darwin18)*].
+ Compiler is *gcc* [*Apple LLVM version 10.0.1 (clang-1001.0.46.4)*].
+ Test runtime is 5 seconds for each size. See code below.
+ With the *-O3* flag, gcc may replace some of our implementation with its own. Using the *-fno-builtin* flag prevents this behavior.

### Basic implementation & improved implementation without aligned memory

| Size\flag 	|   -O3 -fno-builtin   	|    -O2    	|  -Os  |   (none)  	|
|-----------	|:----------------:	|:--------:	|:----:	|:--------:	|
| 1         	|        100       	|   98  	|  98 	|   98  	|
| 10        	|        98       	|   98  	|  100 	|   95  	|
| 100       	|        90        	|   89  	|  89 	|   68   	|
| 1K        	|        48        	|   47  	|  45 	|   19   	|
| 10K       	|        13        	|   13  	|  11 	|    3   	|
| 100K      	|        10       	|   10  	|  9 	|    3   	|
| 1M        	|        13        	|   15  	|  13 	|    3   	|


### Improved implementation with aligned memory

| Size\flag 	|   -O3 -fno-builtin   	|  -O2  | -Os   |   (none)  	|
|-----------	|:----------------:	|:---:	|:---:	|:------:	|
| 1         	|        104       	| 103 	| 101 	|   98  	|
| 10        	|        100       	| 102 	| 101 	|   98   	|
| 100       	|        101       	| 101 	| 100 	|   92  	|
| 1K        	|        81       	|  83 	|  82 	|   56   	|
| 10K       	|        45       	|  45 	|  45 	|   18   	|
| 100K      	|        46       	|  46 	|  44 	|   15   	|
| 1M        	|        66        	|  67 	|  66 	|   20   	|

### Test function

	# include <stdio.h>
	# include <time.h>
	# include <string.h>
	# include <stdlib.h>
	# include <libft.h>

	void	memccpy_speed_test(int len, int second, char *dst, char *src1, char *src2, void *(mem)(void *, const void *, int, size_t))
	{
		clock_t			chrono;
		clock_t			start;
		unsigned char	chr;
		size_t			i;

		chrono = 0;
		chr = 0;
		i = 0;
		memset(src1, 0xff, len);
		memset(src2, 0, len);
		memset(dst, 0, len);
		src1[len - 1] = 0;
		src2[len - 1] = 0xff;
		start = clock();
		while (chrono < second * CLOCKS_PER_SEC)
		{
			if (i % 2)
				mem(dst, src1, 0,len);
			else
				mem(dst, src2, 0xf, len);
			i++;
			chrono = clock() - start;
		}
		printf("%zu\n", i);
	}

# Other implementations
+ [MUSL libc memccpy]( https://github.com/esmil/musl/blob/master/src/string/memccpy.c )
+ [GNU libc memccpy]( https://github.com/lattera/glibc/blob/master/string/memccpy.c )
