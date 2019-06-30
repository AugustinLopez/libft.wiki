# Introduction

From [The Open Group Base Specifications issue 7, 2018]( https://pubs.opengroup.org/onlinepubs/9699919799/ ):

    #include <string.h>

    void *memset(void *s, int c, size_t n);

+ The *memset*() function shall copy *c* (converted to an **unsigned char**) into each of the first *n* bytes of the object pointed to by *s*.
+ The *memset*() function shall return *s*; no return value is reversed to indicate an error.
+ No error are defined.

# Basic implementation

A straightforward implementation of *memset*() uses the C data type *char* to write **1 byte per iteration**. 

	#include <string.h>
	
	void	*ft_memset(void *s, int c, size_t n)
	{
		char	*pc;

		pc = (char *)s;
		while (n--)
			*pc++ = (char)c;
		return (s);
	}

# Improved implementation

+ It is usually possible to write ***N* bytes per iteration** without increasing the time length of the iteration.
The *N* value is [architecture-dependent]( https://en.wikipedia.org/wiki/Word_(computer_architecture) ).
+ However, the time length of the iteration will increase if the memory [is misaligned]( https://en.wikipedia.org/wiki/Data_structure_alignment ).
+ Moreoever, most compiler have optimization rules specific to *memset*() behavior. Our basic implementation is easy to identify as a *memset*(); it might not be the case for a complex one.
+ Optimization such as [loop unrolling]( https://en.wikipedia.org/wiki/Loop_unrolling ) are left to the compiler.

The following implementation is written for a *x64* architecture (*N* = 8) with potential memory misalignement.

	#include <string.h>
   
	void	*ft_memset(void *s, int c, size_t n)
	{
		long long	mask;
		long long	*pll;
		char		*pc;
		
		pc = (char *)s;
		if (n >= 8)
		{
			//memory alignement loop
			while ((long long)pc & 0x7)
			{
				*pc++ = (char)c;
				--n;
			}
			//bitmask to be copied at each iteration
			mask = (char)c;
			mask = (mask << 8) | mask;
			mask = (mask << 16) | mask;
			mask = (mask << 32) | mask;
			pll = (long long *)pc;
			while (n >= 8)
			{
				*pll++ = mask;
				n -= 8;
			}
			pc = (char *)pll;
		}
		while (n--)
			*pc++ = (char)c;
		return (s);
	}

# Speed tests comparison

+ Result are a percentage of the performance against a glibc memset [*ldd (Ubuntu GLIBC 2.27-3ubuntu1) 2.27*].
+ Compiler is *gcc* [*(Ubuntu 7.3.0-27ubuntu1~18.04) 7.3.0*].
+ Test runtime is 5 seconds for each size. See code below.
+ With the *-O3* flag, gcc replaces our implementation of *memset*() with its own. Using the *-fno-builtin* flag prevents this behavior.


### Basic implementation

| Size\flag 	|   -O3 -fno-builtin   	|    -O2    	|  -Os  |   (none)  	|
|-----------	|:----------------:	|:--------:	|:----:	|:--------:	|
| 1         	|        105       	|  101  	| 104 	|   100  	|
| 10        	|        97        	|  101  	|  99 	|   100  	|
| 100       	|        99        	|   98  	|  96 	|   85   	|
| 1K        	|        98        	|   81  	|  82 	|   42   	|
| 10K       	|        96        	|   35  	|  34 	|    7   	|
| 100K      	|        103       	|   13  	|  12 	|    2   	|
| 1M        	|        79        	|   10  	|  10 	|    2   	|


### Improved implementation

| Size\flag 	|   -O3 -fno-builtin   	|  -O2  | -Os   |   (none)  	|
|-----------	|:----------------:	|:---:	|:---:	|:------:	|
| 1         	|        104       	| 101 	| 100 	|   100  	|
| 10        	|        96        	| 101 	|  98 	|   98   	|
| 100       	|        99        	| 100 	|  96 	|   97   	|
| 1K        	|        100       	|  97 	|  97 	|   84   	|
| 10K       	|        100       	|  90 	|  79 	|   40   	|
| 100K      	|        102       	|  77 	|  61 	|   16   	|
| 1M        	|        79        	|  67 	|  56 	|   13   	|

### Test function

	# include <stdio.h>
	# include <time.h>

	void	memset_speed_test(int len, int second, char *buff,
							void *(mem)(void *, int, size_t))
	{
		clock_t			chrono;
		clock_t			start;
		unsigned char		chr;
		size_t			i;

		chrono = 0;
		chr = 0;
		i = 0;
		mem(buff, chr, len);
		start = clock();
		while (chrono < second * CLOCKS_PER_SEC)
		{
			mem(buff, ++chr, len);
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