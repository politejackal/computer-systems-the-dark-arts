Lines starting with `#` aren't C code. They are instructions for the preprocessor, which runs before the compiler even sees the code. Our program has one: `#include <stdio.h>`.

`stdio.h` is a real file on the system, at `/usr/include/stdio.h`. (Fun fact: try catting the `stdio.h` file! Though you might not understand much!)

So the preprocessor literally pastes the contents of that file into your program, all that you just saw, if you did! And if `stdio.h` itself has `#include` lines, those files get pasted in too.

## See it yourself

If you pass the `-E` argument to `gcc`, it runs only the preprocessor step and stops. You need to specify `-o` followed by the name of the file you want, otherwise the output is just printed on your terminal instead of being saved to a file.

```
hacker@dojo:~$ gcc -E hello.c -o hello.i
hacker@dojo:~$ ls
hello.c  hello.i
```

At the very end of `hello.i`, you will find your own code, untouched:

```
hacker@dojo:~$ tail -5 hello.i
int main(void)
{
    printf("Hello!\n");
    return 0;
}
```

You might already know why `stdio.h` is needed. You use `printf`, but you never wrote it! `stdio.h` tells the compiler that `printf` exists and how to call it. You can find that line inside `hello.i`:

```
hacker@dojo:~$ grep "int printf" hello.i
extern int printf (const char *__restrict __format, ...);
```

But notice, this only tells the compiler about `printf`. The actual code of `printf` is not here! It gets added later, in the linking step.

Don't get confused! `hello.i` will still have some lines starting with `#`, but they are just there so that the compiler can point to the right file and line number when we make some mistake!

Challenge time!

The flag is in `/flag`, but you can't read it, only root can! Luckily, `/challenge/run` runs the preprocessor as root on any `.c` file you give it:

```
hacker@dojo:~$ /challenge/run yourfile.c
```

Behind the scenes, it simply runs `gcc -E yourfile.c` for you, as root, and prints the output on your terminal.

Remember what #include does? Write a .c file that makes the preprocessor paste /flag into your program, and the flag will show up in the output, because the preprocessor prints out your whole program, including everything it pasted in!
Hint: `#include` doesn't only work with `< >`. You can also give it the full path of a file in quotes, like `#include "/some/file"`.
