# Introduction

From [The Open Group Base Specifications issue 7, 2018]( https://pubs.opengroup.org/onlinepubs/9699919799/ ):

    #include <string.h>

    void *memcpy(void *restrict s1, const void *restrict s2, size_t n);

+ The *memcpy*() function shall copy *n* bytes from the object pointed to by *s2* into the object pointed to by *s1*. 
If copying takes place between objects that overlap, the behavior is undefined.
+ The *memcpy*() function shall return *s1*; no return value is reversed to indicate an error.
+ No error are defined.

# Basic implementation

A straightforward implementation of *memcpy*() uses the C data type *char* to copy **1 byte per iteration**. 

	#include <string.h>
	
	void	*ft_memcpy(void *restrict s1, const void *restrict s2, size_t n)
	{
		char	*dst;
		char	*src;

		dst = (char *)s1;
		src = (char *)s2;
		while (n--)
			*dst++ = *src++;
		return (s1);
	}


# Improved implementation

+ It is usually possible to write ***N* bytes per iteration** without increasing the time length of the iteration.
The *N* value is [architecture-dependent]( https://en.wikipedia.org/wiki/Word_(computer_architecture) ).
+ However, the time length of the iteration will increase if the memory [is misaligned]( https://en.wikipedia.org/wiki/Data_structure_alignment ).
+ Moreover, optimization becomes **more** complex and architecture-dependent (involving concept such as [endianness]( https://en.wikipedia.org/wiki/Endianness ) ) 
if the *destination* and *source* memory are not aligned between themselves.
+ Optimization relying on [buffer overflow]( https://en.wikipedia.org/wiki/Buffer_overflow ), [buffer over-read]( https://en.wikipedia.org/wiki/Buffer_over-read ) and other undefined behaviors will not be used for this implementation.
+ Optimization such as [loop unrolling]( https://en.wikipedia.org/wiki/Loop_unrolling ) are left to the compiler.

The following implementation is written for a *x64* architecture (*N* = 8) with potential memory misalignement. 
**Performances will not increase if** the *source* and the *destination* are misaligned between themselves.
Improving performances in this case is possible at the cost of increased code size and complexity: see *Other implementations* section below.


	#include <string.h>

	void	*ft_memcpy(void *restrict s1, const void *restrict s2, size_t n)
	{
		char		*cdst;
		char		*csrc;
		long long	*lldst;
		long long	*llsrc;
	
		cdst = (char *)s1;
		csrc = (char *)s2;
		if ((n >= 8) && (((long long)s1 & 0x7) == ((long long)s2 & 0x7)))
		{
			while ((long long)cdst & 0x7)
			{
				*cdst++ = *csrc++;
				--n;
			}
			lldst = (long long *)cdst;
			llsrc = (long long *)csrc;
			while (n >= 8)
			{
				*lldst++ = *llsrc++;
				n -= 8;
			}
			cdst = (char *)lldst;
			csrc = (char *)llsrc;
		}
		while (n--)
			*cdst++ = *csrc++;
		return (s1);
	}



# Speed tests comparison

+ Result are a percentage of the performance against a glibc memcpy [*ldd (Ubuntu GLIBC 2.27-3ubuntu1) 2.27*].
+ Compiler is *gcc* [*(Ubuntu 7.3.0-27ubuntu1~18.04) 7.3.0*]. 
+ Test runtime is 5 seconds for each size. See code below.
+ With the *-O3* flag, gcc replaces our implementation of *memcpy*() with its own. Using the *-fno-builtin* flag prevents this behavior.


### Basic implementation & improved implementation without aligned memory

| Size\flag 	|   -O3 -fno-builtin   	|    -O2    	|  -Os  |   (none)  	|
|-----------	|:----------------:	|:--------:	|:----:	|:--------:	|
| 1         	|        100       	|  100  	| 100 	|   99  	|
| 10        	|        101       	|   99  	|  100 	|   98  	|
| 100       	|        99        	|   98  	|  96 	|   87   	|
| 1K        	|        96        	|   79  	|  75 	|   41   	|
| 10K       	|        91        	|   31  	|  26 	|    7   	|
| 100K      	|        102       	|   15  	|  12 	|    3   	|
| 1M        	|        83        	|   14  	|  12 	|    3   	|


### Improved implementation with aligned memory

| Size\flag 	|   -O3 -fno-builtin   	|  -O2  | -Os   |   (none)  	|
|-----------	|:----------------:	|:---:	|:---:	|:------:	|
| 1         	|        100       	| 101 	| 100 	|   99  	|
| 10        	|        99        	| 101 	|  99 	|   100   	|
| 100       	|        100       	| 100 	|  99 	|   97  	|
| 1K        	|        98       	|  97 	|  96 	|   83   	|
| 10K       	|        94       	|  85 	|  77 	|   37   	|
| 100K      	|        103       	|  83 	|  69 	|   19   	|
| 1M        	|        84        	|  77 	|  70 	|   19   	|

### Test function

	# include <stdio.h>
	# include <time.h>

	void	memcpy_speed_test(int len, int second, char *dst, char *src1,
							char *src2, void *(mem)(void *, const void *, size_t))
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
		start = clock();
		while (chrono < second * CLOCKS_PER_SEC)
		{
			if (i % 2)
				mem(dst, src1, len);
			else
				mem(dst, src2, len);
			i++;
			chrono = clock() - start;
		}
		printf("%zu\n", i);
	}


# Other implementations
+ [Some example implementations of memset]( https://github.com/Smattr/memset )
+ [MUSL libc memset]( http://git.musl-libc.org/cgit/musl/tree/src/string/memset.c )
+ [GNU libc memset]( https://github.com/lattera/glibc/blob/master/string/memset.c )

# Further reading
+ [Dead Store Elimination (Still) Considered Harmful]( https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-yang.pdf ): Zhaomo Yang, Brian Johannesmeyer, Anders Trier Olesen, Sorin Lerner, Kirill Levchenko. 26th USENIX Security Symposium. August 2017.