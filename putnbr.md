# Introduction

From the [libft PDF subject]( https://github.com/AugustinLopez/libft/blob/master/rcs/libft.pdf ):

| Name                  | ft_putnbr                                         |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putnbr(int n);                    		|
| **Description**	  	| Outputs the integer n to the standard output.		|
| **Param. #1**  	  	| The integer to output.                    		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|

| Name                  | ft_putnbr_fd                                      |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putchar_fd(int n, int fd);         		|
| **Description**	  	| Outputs the integer n to the file descriptor fd.	|
| **Param. #1**  	  	| The integer to output.                    		|
| **Param. #2**  	  	| The file descriptor.                        		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|

# Implementation

	#include <unistd.h>

	void		ft_putnbr_fd(int n, int fd)
	{
		unsigned int	pow10;
		unsigned int	log;
		unsigned int	buf;
		int				ret;
		char			c;

		log = 0;
		pow10 = 1;
		ret = n;
		while ((ret /= 10))
			++log;
		buf = ++log;
		while (--buf)
			pow10 *= 10;
		buf = n < 0 ? -n : n;
		ret = n < 0 ? write(fd, "-", 1) : 0;
		while (log--)
		{
			c = buf / pow10 + '0';
			ret += write(fd, &c, 1);
			buf %= pow10;
			pow10 /= 10;
		}
		//On some distribution, ignoring write return value may trigger compiler warning.
		//Silencing those warning is necessary due to our mandatory compilation flags.
		//The best solution would be to return ret, but the prototype should not be modified.
		(void)ret;
	}

# Note

The following calls are equivalent:

	ft_putnbr(n);
	ft_putnbr_fd(n, STDOUT_FILENO);
