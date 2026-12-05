`gcc hello.o -o hello` takes the object file and only runs the last step: linking, which turns it into an executable.

`puts` (the function that prints text to the terminal) isn't in `hello.o`. Remember, you didn't write it! It's in the C library, `libc`, which every C program uses. The linker's job is to connect your code to it.

Let's run the command and get the executable `hello` file. Then let's disassemble it using the same command from before, `objdump -d -M intel hello`, and compare it with `hello.o`:

```
hello.o:  e8 00 00 00 00    call   17 <main+0x17>
hello:    e8 f0 fe ff ff    call   1050 <puts@plt>
```

The linker filled in the blank (the zeroes). You don't need to understand the new bytes, you only need to see that the zeroes are replaced, and `main` is now calling `puts`, which, recall, is the function that prints!

Now, there is another useful command: `ldd`. `ldd hello` shows which libraries the program needs. Here is what we got when we ran it on our computer (the numbers on the right will be different for you):

```
hacker@dojo:~$ ldd hello
	linux-vdso.so.1 (0x00007f5a9fd57000)
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f5a9fa00000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f5a9fd59000)
```

See `libc.so.6`? That's the C library, where `puts` lives!

Phew, that was a lot! Now let's run it!

```
hacker@dojo:~$ ./hello
Hello!
```

It prints `Hello!`. The pipeline is complete!

## Put the pieces together!

Link your `hello.o` into the executable `hello` yourself, then hand it to the challenge:

```
hacker@dojo:~$ /challenge/run hello
```

If it's really the linked `hello`, the challenge will ask you which library file it needs for `puts`. Use `ldd` to find out!
