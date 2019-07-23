# Introduction

From [The Open Group Base Specifications issue 7, 2018]( https://pubs.opengroup.org/onlinepubs/9699919799/ ):

    #include <string.h>

    void *memset(void *s, int c, size_t n);

+ The *memset*() function shall copy *c* (converted to an **unsigned char**) into each of the first *n* bytes of the object pointed to by *s*.
+ The *memset*() function shall return *s*; no return value is reversed to indicate an error.
+ No error are defined.

# Implementation

### Basic implementation

*Relevant concepts: [Operator precedence]( https://en.wikipedia.org/wiki/Operators_in_C_and_C%2B%2B#Operator_precedence ),
[type casting]( https://en.wikipedia.org/wiki/Type_conversion#C-like_languages ).*


	#include <string.h>
	
	void	*ft_memset(void *s, int c, size_t n)
	{
		unsigned char	*pc;

		pc = (unsigned char *)s;
		while (n--)
			*pc++ = (char)c;
		return (s);
	}
	


### Improved implementation

*For more information, please refer to the [Optimization Concepts]( https://github.com/AugustinLopez/libft/wiki/Optimization_Concepts ) page.*


	#include <string.h>
	#include <stdint.h>

	void	*ft_memset(void *s, int c, size_t n)
	{
		uint64_t		c_each_byte;
		uint64_t		*pll;
		unsigned char	*pc;
		
		pc = (unsigned char *)s;
		if (n >= 8)
		{
			while (((uintptr_t)pc & 0x7))
			{
				*pc++ = (unsigned char)c;
				--n;
			}
			c_each_byte = (unsigned char)c;
			c_each_byte = (c_each_byte << 8) | c_each_byte;
			c_each_byte = (c_each_byte << 16) | c_each_byte;
			c_each_byte = (c_each_byte << 32) | c_each_byte;
			pll = (uint64_t *)pc;
			while (n >= 8)
			{
				*pll++ = c_each_byte;
				n -= 8;
			}
			pc = (unsigned char *)pll;
		}
		while (n--)
			*pc++ = (unsigned char)c;
		return (s);
	}

# Speed tests

+ Results are a percentage of the performance against a glibc memset [*ldd (Ubuntu GLIBC 2.27-3ubuntu1) 2.27*].
+ Compiler is *gcc* [*(Ubuntu 7.3.0-27ubuntu1~18.04) 7.3.0*].
+ for each size the test runtime is 5 seconds.

### Basic implementation

| Size\flag 	| -O3 -fno-builtin  |    -O2   	|  -Os  |   (none) 	|
|-----------	|----------------:	|--------:	|----:	|--------:	|
| 1         	|        99%       	|  104%  	| 101%	|   100%  	|
| 10        	|        100%      	|  101%  	| 100% 	|   101%  	|
| 100       	|        100%     	|   97%  	|  96% 	|    87%  	|
| 1K        	|        105%      	|   83%  	|  81% 	|    41%   	|
| 10K       	|        100%     	|   35%  	|  35% 	|     8%   	|
| 100K      	|        104%     	|   12%  	|  13% 	|     2%   	|
| 1M        	|        79%      	|   10% 	|  10% 	|     2%   	|


### Improved implementation

| Size\flag 	| -O3 -fno-builtin 	|  -O2  | -Os   |   (none) 	|
|-----------	|---------------:	|----:	|---:	|------:	|
| 1         	|        102%    	| 100% 	| 100% 	|   98%  	|
| 10        	|        101%      	| 102%	|  99% 	|   99%   	|
| 100       	|        98%       	| 101%	| 101% 	|   98%   	|
| 1K        	|        101%      	|  95% 	|  95% 	|   84%   	|
| 10K       	|        98%        |  88% 	|  78% 	|   41%   	|
| 100K      	|        99%       	|  74% 	|  57% 	|   17%   	|
| 1M        	|        80%        |  68%	|  53% 	|   13%   	|

### Test function

	# include <time.h>
	# include <string.h>
	# include <stdlib.h>

	size_t	memset_speed_test(int len, int second, void *(mem)(void *, int, size_t))
	{
		unsigned char	chr = 0;
		clock_t			chrono = 0;
		clock_t			start = 0;
		size_t			i = 0;
		void			*buff;

		if (!(buff = malloc(len)))
			exit(1);
		memset(buff, 0, len);
		start = clock();
		while (chrono < second * CLOCKS_PER_SEC)
		{
			mem(buff, ++chr, len);
			i++;
			chrono = clock() - start;
		}
		free(buff);
		return (i);
	}


# Other implementations
+ [Some example implementations of memset]( https://github.com/Smattr/memset )
+ [MUSL libc memset]( http://git.musl-libc.org/cgit/musl/tree/src/string/memset.c )
+ [GNU libc memset]( https://github.com/lattera/glibc/blob/master/string/memset.c )

# Further reading
+ [Dead Store Elimination (Still) Considered Harmful]( https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-yang.pdf ): Zhaomo Yang, Brian Johannesmeyer, Anders Trier Olesen, Sorin Lerner, Kirill Levchenko. 26th USENIX Security Symposium. August 2017.