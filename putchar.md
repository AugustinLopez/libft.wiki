# Introduction

From the [libft PDF subject]( https://github.com/AugustinLopez/libft/blob/master/rcs/libft.pdf ):

| Name                  | ft_putchar                                        |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putchar(char c);                    		|
| **Description**	  	| Outputs the character c to the standard output.	|
| **Param. #1**  	  	| The character to output.                    		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|

| Name                  | ft_putchar_fd                                     |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putchar_fd(char c, int fd);         		|
| **Description**	  	| Outputs the character c to the file descriptor fd.|
| **Param. #1**  	  	| The character to output.                    		|
| **Param. #2**  	  	| The file descriptor.                        		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|

# Implementation

	#include <unistd.h>

	void	ft_putchar_fd(char c, int fd)
	{
		int				ret;
		unsigned char	s[2];

		if (c >= 0)
			ret = write(fd, &c, 1);
		else
		{
			s[1] = c;
			if (c < 0xc0)
				s[0] = 0xc2;
			else
			{
				s[1] -= 0x40;
				s[0] = 0xc3;
			}
			ret = write(fd, s, 2);
		}
		//On some distribution, ignoring write return value may trigger compiler warning.
		//Silencing those warning is necessary due to our mandatory compilation flags.
		//The best solution would be to return ret, but the prototype should not be modified..
		(void)ret;
	}

# Note

The following calls are equivalent:

	ft_putchar(c);
	ft_putchar_fd(c, STDOUT_FILENO);

This implementation introduces one non-requested behavior:

- **The Latin-1 Supplement UTF-8 table is used if c value is negative**

# Further Reading
- [UTF-8 Char Table]( https://www.utf8-chartable.de/unicode-utf8-table.pl )
