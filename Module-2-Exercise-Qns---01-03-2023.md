MCQ - Questions - 02-03-2023
============================

1. 
#include<stdio.h>
a() 
{
	printf("Function");
}
b()
{
	printf("Function in C");
}
c()
{
	printf("C function");
}
main()
{
	int (*ptr[3])();
	ptr[0] = a;
	ptr[1] = b;
	ptr[2] = c;
	ptr[2]();
	return 0;
}

A. Function

B. Function in C

C. C function

D. None of the above


2. 
#include<stdio.h>
int function();
main()
{
	int i;
	i = function();
	printf("%d", i);
	return 0;
}
function()
{
	int a;
	a = 250;
}

A. Runtime error

B. 0

C. 250

D. 1


3.
#include<stdio.h>
int main()
{
	function();
	return  0;
}
void function()
{
	printf("Function in C is awesome");
}
A. Function in C is awesome

B. no output

C. Runtime error

D. Compilation error

4.
#include<stdio.h>
int main()
{
	int num = _a_123(4);
	printf("%d\n", --num);
	return 0;
}
int _a_123(int num)
{
	return(num++);
}
A. 3

B. Compilation error

C. 4

D. 5

5.
#include<stdio.h>
int main()
{
	char c = ' ', x;
	getc(c);
	if((c >= 'a') && (c <= 'z'))
	x = convert(c);
	printf("%c", x);
	return 0;
}
A. Runtime Error

B. Any symbols or special characters

C. Compilation Error

D. B

6.
#include<stdio.h>
void abc();
int *ptr;
int main()
{
	int i, *p = &i;
	abc();
	return 0;
}
void  abc()
{
	int i = 0;
	ptr = &i;
	ptr++;
	*ptr = 3;
	printf("\nFunction in C %d", i);
}
A. Function in C 0

B. Function in C 1

C. Function in C 2

D. No output

7.
#include<stdio.h>
char normal[15] = "Ambulance";
char accident[15];
int main()
{
	swab(normal, accident, strlen(normal +1));
	printf ("%s\n", normal);
	return 0;
}
A. Ambulance

B. mAubalcne

C. mAubalcn

D. ecnalubmA

8.
#include<stdio.h>
void ptr(char**);
int main()
{
	char *argv[] = { "abc", "def", "ghi", "jkl", "mno", "pqr" };
	ptr(argv);
	return 0;
}
void ptr(char **p)
{
	char *t;
	t = (p += sizeof(int))[-1];
	printf("%s\n", t);
}
A. ghi

B. jkl

C. mno

D. pqr

9.
#include<stdio.h>
void fun(int*, int);
void (*ptr[1])(int*, int);
int main()
{
	int a = 2;
	int b = 4;
	ptr[0] = fun;
	ptr[0](&a, b);
	printf("%d %d ", a, b);
	return 0;
}
void fun(int *p, int q)
{
	int tmp = *p;
	*p = q;
	q = tmp;
}
A. 2 2

B. 4 2

C. 4 4

D. 2 4

10.
#include<stdio.h>
int main()
{
int i = 0;
while(i+1)
	while(i<<2)
		while(i4)
		{
			printf("Loop ");
			if(i == 3)
				break;
		}
		return 0;
}
A. Loop Loop Loop

B. Loop Loop

C. Loop

D. Infinite Loop

11.
#include<stdio.h>
int main()
{
	int i = 0;
	while(++i)
	{
		i == --i?i = 0:i = 1;	 
    }
	printf("%d", i);
	return 0;
}
A. 0

B. Infinite Loop

C. 1

D. Compilation Error

12.
#include<stdio.h>
int main()
{
	int i = 1;
	do 
	{
		while(i)
			i--;
		for(i++;0;i++);
		break;
	}while(1);
	printf("%d", i);
	return 0;
}
A. 1

B. 2

C. 0

D. Infinite Loop

13.
#include<stdio.h>
int main(){
	int i = -1;
	do 
	{
		printf("HiDoWhile ");
	}while(i++);
	return 0;
}
A. Compilation Error

B. HiDoWhile

C. HiDoWhile HiDoWhile HiDoWhile

D. HiDoWhile HiDoWhile

14.
#include<stdio.h>
int main(){
	while(!printf("Steve is awesome"));
	return 0;
}
A. Steve is awesome

B. Infinite Loop

C. Prints Nothing

D. None of the Above

15.
#include<stdio.h>
int main()
{
	int i[3] = {1, 4, 0};
	while(i[2] == i[3])
	{
		if(i[3])
	    printf("Loop ");
		else
		break;
	}
	return 0;
}
A. Compilation Error

B. Runtime Error

C. Prints Nothing

D. Loop## ### ## # 