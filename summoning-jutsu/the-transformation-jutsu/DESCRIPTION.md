Now the next step is the compilation step, naturally! Here, the compiler takes our C code (well, the preprocessed `hello.i`) and turns it into assembly!

By default, `gcc` gives us the assembly in AT&T syntax, but we will be using Intel x86-64 syntax in this entire series. We can change this by passing `-masm=intel` to `gcc -S`. `-S` tells `gcc` to stop right after the compilation step, and it saves the result in `hello.s` for us, no `-o` needed this time.

Now let's run it and then `cat` the `hello.s` file:

```
hacker@dojo:~$ gcc -S -masm=intel hello.c
hacker@dojo:~$ cat hello.s
	.file	"hello.c"
	.intel_syntax noprefix
	.text
	.section	.rodata
.LC0:
	.string	"Hello!"
	.text
	.globl	main
	.type	main, @function
main:
.LFB0:
	.cfi_startproc
	endbr64
	push	rbp
	.cfi_def_cfa_offset 16
	.cfi_offset 6, -16
	mov	rbp, rsp
	.cfi_def_cfa_register 6
	lea	rax, .LC0[rip]
	mov	rdi, rax
	call	puts@PLT
	mov	eax, 0
	pop	rbp
	.cfi_def_cfa 7, 8
	ret
	.cfi_endproc
...
```

Woah, that's a lot! Don't worry, you don't need to understand the instructions yet. Here's how to read it:

* Lines that start with a dot, like `.globl main`, are just instructions for the assembler, not what the CPU runs. The one exception worth noting is `.string`, which holds your text, like `"Hello!"`.
* Lines that end with a colon, like `main:` or `.LC0:`, are labels. They just give a name to that spot, so other code can refer to it. Careful, `.LC0:` starts with a dot, but it's a label!
* Everything else, like `push rbp` or `ret`, is an actual instruction the CPU runs.

Now look closely. We wrote `printf("Hello!\n")`, but the assembly calls `puts` a few lines ahead, and the `\n` is gone from the string! The compiler saw that `puts` does the same job here (it adds the newline itself), so it swapped it in for us. This is a really important lesson: the compiler doesn't always do exactly what you wrote, and as a hacker, you always trust the assembly over the source code! ;)

## Your turn!

Compile `hello.c` into assembly yourself, in Intel syntax. Then hand your `.s` file to the challenge:

```
hacker@dojo:~$ /challenge/run hello.s
```

If it's really the Intel syntax assembly of `hello.c`, the challenge will ask you one question about it. Look at your `hello.s` and answer it to get the flag!

Hint: to print the text, `main` calls another function. There is only one `call` instruction in `main`, so you can easily find which function it is!
