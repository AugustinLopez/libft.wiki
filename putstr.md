# Introduction

From the [libft PDF subject]( https://github.com/AugustinLopez/libft/blob/master/rcs/libft.pdf ):

| Name                  | ft_putstr                                         |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putstr(char const \*s);             		|
| **Description**	  	| Outputs the string s to the standard output.		|
| **Param. #1**  	  	| The string to output. 	                   		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|

| Name                  | ft_putstr_fd                                      |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putstr_fd(char const \*s, int fd);   		|
| **Description**	  	| Outputs the string s to the file descriptor fd.	|
| **Param. #1**  	  	| The string to output. 	                   		|
| **Param. #2**  	  	| The file descriptor.                        		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|

| Name                  | ft_putendl                                        |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putendl(char const \*s);             		|
| **Description**	  	| Outputs the string s to the standard output followed by a '\n'.		|
| **Param. #1**  	  	| The string to output. 	                   		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|

| Name                  | ft_putendl_fd                                     |
|---------------------- | ------------------------------------------------	|
| **Prototype**	 	  	| void ft_putendl_fd(char const \*s, int fd);   	|
| **Description**	  	| Outputs the string s to the file descriptor fd followed by a '\n'.	|
| **Param. #1**  	  	| The string to output. 	                   		|
| **Param. #2**  	  	| The file descriptor.                        		|
| **Return value** 		| None.                                       		|
| **Libc Functions** 	| *write(2)*.                                 		|


# Implementation

	#include "libft.h"
	#include <unistd.h>

	void	ft_putstr_fd(char const *c, int fd)
	{
		int	ret;

		ret = write(fd, c, ft_strlen(c));
		//On some distribution, ignoring write return value may trigger compiler warning.
		//Silencing those warning is necessary due to our mandatory compilation flags.
		//The best solution would be to return ret, but the prototype should not be modified.
		(void)ret;
	}

	void	ft_putendl_fd(char const *c, int fd)
	{
		int	ret;

		ret = write(fd, c, ft_strlen(c));
		ret += write(fd, "\n", 1);
		(void)ret;
	}



# Note

The following calls are equivalent:

	ft_putstr(s);
	ft_putstr_fd(s, STDOUT_FILENO);


	ft_putendl(s);
	ft_putendl_fd(s, STDOUT_FILENO);
