Great stuff! Now let's get some binary stuff! Before, we passed `-S`, but if we pass `-c` to `gcc`, the compilation stops at the object file: the file which contains the machine code, one step before the executable file. It gives us just the `hello.o`:

```
hacker@dojo:~$ gcc -c hello.c
hacker@dojo:~$ ls
hello.c  hello.o
```

Now if we `cat` it, we get some garbage which we can't read (me at least). But we can definitely turn it back into assembly using `objdump`! We pass in `-d` to disassemble it (turn the machine code back into assembly), and `-M intel` to get the output in Intel syntax. This works like catting, but for object files:

```
hacker@dojo:~$ objdump -d -M intel hello.o
...
0000000000000000 <main>:
   0:	f3 0f 1e fa          	endbr64
   4:	55                   	push   rbp
   5:	48 89 e5             	mov    rbp,rsp
   8:	48 8d 05 00 00 00 00 	lea    rax,[rip+0x0]        # f <main+0xf>
   f:	48 89 c7             	mov    rdi,rax
  12:	e8 00 00 00 00       	call   17 <main+0x17>
  17:	b8 00 00 00 00       	mov    eax,0x0
  1c:	5d                   	pop    rbp
  1d:	c3                   	ret
```

Each line has three parts: on the left, the offset of the instruction inside `main` (in hex, of course!), in the middle, the bytes of the instruction, and on the right, the instruction itself. Notice that the labels and the lines starting with a dot from `hello.s` are gone. Only the instructions made it into the object file!

Now the interesting, or the confusing part: instructions are just bytes! Just like `c3` in hex is the number 195 in decimal, when seen through a different view, we get a different answer. And this time, they are viewed as instructions! `c3` is `ret`, and `55` is `push rbp`. Simple as that! Some instructions take just 1 byte, and some take more, like `call`, which takes 5.

## The empty call

Notice the code from our `hello.o` again:

```
0000000000000000 <main>:
   0:	f3 0f 1e fa          	endbr64
   4:	55                   	push   rbp
   5:	48 89 e5             	mov    rbp,rsp
   8:	48 8d 05 00 00 00 00 	lea    rax,[rip+0x0]        # f <main+0xf>
   f:	48 89 c7             	mov    rdi,rax
  12:	e8 00 00 00 00       	call   17 <main+0x17>
  17:	b8 00 00 00 00       	mov    eax,0x0
  1c:	5d                   	pop    rbp
  1d:	c3                   	ret
```

Notice the line at offset `12`. The byte `e8` stands for the `call` instruction, and it's calling here because the program is calling a function from some other code, not the code you wrote. That's `puts`! But notice the 4 bytes after `e8` are filled with zeroes. This is because the code somebody else wrote is not yet linked, which is exactly what we will do in the next jutsu!

## Show me what you've got!

Compile `hello.c` into an object file yourself, then hand it to the challenge:

```
hacker@dojo:~$ /challenge/run hello.o
```

If it's really the object file of `hello.c`, the challenge will ask you a question about its bytes. Use `objdump` to find the answer!
