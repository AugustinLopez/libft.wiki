# Introduction

From the [libft PDF subject]( https://github.com/AugustinLopez/libft/blob/master/rcs/libft.pdf ):

| Name                  | ft_memdel                                                                                                                     |
|---------------------- | -----------------------------------------------------------------------------------------------------------------------	|
| **Prototype**	 	  	| void ft_memdel(void **ap);                                                                                                  	|
| **Description**	  	| takes as a parameter the address of a memory area that needs to be freed with **free(3)**, then puts the pointer to *NULL*. 	|
| **Param. #1**  	  	| A pointer's address that needs its memory freed and set to *NULL*.                                                          	|
| **Return value** 		| None.                                                                                                                       	|
| **Libc Functions** 	| *free(3)*.                                                                                                                  	|

	#include <stdlib.h>
	void	ft_memdel(void **ap);

+ The *ft_memdel*() shall free the object pointed to by *\*ap* and set the value of the pointer *\*ap* to *NULL*.
+ The *ft_memdel*() function shall not return a value.
+ No error are defined.

# Implementation

	#include <stdlib.h>
	
	void	memdel(void **ap)
	{
		if (!*ap)
			return ;
		free(*ap);
		*ap = NULL;
	}

This implementation introduces one non-requested behavior:

1.	**A *NULL \*ap* pointer causes the function to end immediately.**
The pointer *\*ap* might have been set to *NULL* by a previous call to *memdel*().
This behavior helps preventing *double free* by making subsequent call to *memdel*() safe.

A second non-requested behavior was originally present:

2.	**A *NULL ap* pointer causes the function to end immediately.**
This behavior prevented the function from crashing if a *NULL ap* parameter was sent.
But it would hide errors in an abnormal scenario.

# Note

In order to free an object pointed to by *ptr* with *memdel*(), it is recommended to use the following format.
It ensures the intended behavior of the function without triggering compiler warning(s):
	
	memdel((void **)&ptr);

# Further Reading
+ [Dangling pointer]( https://en.wikipedia.org/wiki/Dangling_pointer )
+ [Common Weakness - Use After Free]( https://cwe.mitre.org/data/definitions/416.html ) : CWE - The MITRE Corporation