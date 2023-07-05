Q: C program to Find first set bit from LSB in given integer.


`int main()`
`{`
	`int num;`
	
	`for(int i=0; i < (sizeof(num)*8) ; i++)`
	`{`
		`if((num >> i) && 1) {`
			`printf("First set bit index - %d\n", i);`
			`break;`
		`}`
	`}`
`}`

`int main()` <br />
`{`
	`int num;`
	`for(int i=0; i < (sizeof(num)*8) && (! ((num >> i) && 1)) ; i++);`
	`i - value is First LSB set bit index `
`}`


Q: C program to Find first set bit from MSB in given number.

`int main()`
`{`
	`int num;`
	
	`for(int i = ((sizeof(num)*8)-1) ; i >= 0 ; i--)`
	`{`
		`if((num >> i) && 1) {`
			`printf("First set bit index - %d\n", i);`
			`break;`
		`}`
	`}`
`}`

Q: Memory holes.

Q: Memory fragmentation
	In static memory - Structure holes.
	In dynamic memory - on heap.  -> https://chortle.ccsu.edu/assemblytutorial/chapter-33/ass33_3.html
	
	
Q: Dangling pointer
Q: int a[3][4] = {1, 2, 3, 4, 4, 3, 2, 1, 7, 8, 9, 0}; what is a+1, and &a+1    ??
Q: int (*ptr)[10];  ptr is a pointer to an array of 10 integers

Q: How to use Variable arguments to functions in C language?
Note: High level
`int sum(int count, ...)`
`{`
	`int sum = 0;`
	`va_list *ptr;			// decleration`
	`va_start(ptr, count);	// initialization`
	`while(count--)`
	`{`
		`sum += va_arg(ptr, int);`
	`}`
	`va_end(ptr);`
	`return sum;`
`}`


