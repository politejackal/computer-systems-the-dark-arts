Now there are different keywords to ask for specific sizes of memory: the data types. The size of these data types can be more than the minimum stated here, because C only guarantees the minimum amount of bytes it assigns for each data type. The machine and the compiler decide the real size, and on today's 64-bit machines, some types get more than the minimum:

| Data type | C guarantees at least | x86-64 Linux |
|---|---|---|
| `char` | 1 byte | 1 byte |
| `short` | 2 bytes | 2 bytes |
| `int` | 2 bytes | 4 bytes |
| `long` | 4 bytes | 8 bytes |
| `long long` | 8 bytes | 8 bytes |
| any pointer (`char *`, `int *`, ...) | not fixed | 8 bytes |

## Signed vs unsigned

Now you are expected to know what signed vs unsigned is. As a recall, in a signed value, the first (leftmost) bit is treated as negative, and the rest add up as is, positively. In an unsigned value, every bit adds up positively, so it can never be negative. Take the byte `11111110`:

* unsigned: 128 + 64 + 32 + 16 + 8 + 4 + 2 = 254
* signed: -128 + 64 + 32 + 16 + 8 + 4 + 2 = -2

Every type above is signed by default. Put `unsigned` in front of it to make it unsigned: `unsigned int`, `unsigned long`, and so on. The size stays the same! `unsigned int` is 4 bytes, just like `int`. Only the way the bits are read changes.

`char` is the odd one out: C lets the machine decide whether a plain `char` is signed or unsigned. On x86-64 Linux, it's signed. If you need to be sure, write `signed char` or `unsigned char`.

## It depends on the machine

Sizes also differ from machine to machine. In this dojo, and in pwn.college overall, we learn the x86-64 Linux thingies, so all the sizes mentioned above are for x86-64 Linux specifically.

## sizeof

So instead of guessing the size of a data type in your code, it's always best to use `sizeof`, which is built into C and gives you the exact size of a data type, or of a variable, in bytes. It looks like a function, but it's actually an operator: the compiler works out the answer while compiling, not while the program runs.

```c
#include <stdio.h>

int main(void)
{
    long count = 0;

    printf("short: %zu\n", sizeof(short));
    printf("long long: %zu\n", sizeof(long long));
    printf("char *: %zu\n", sizeof(char *));
    printf("count: %zu\n", sizeof(count));
    return 0;
}
```

```
hacker@dojo:~$ gcc sizes.c -o sizes
hacker@dojo:~$ ./sizes
short: 2
long long: 8
char *: 8
count: 8
```

Notice the last line: `sizeof` works on variables too, and `count` is a `long`, so it's 8 bytes. `%zu` is how `printf` prints a `sizeof` result.

## size_t

`sizeof` gives back its answer as a `size_t`. `size_t` is C's type for sizes and lengths: how many bytes something takes, or how many bytes to copy. On x86-64 Linux, it's an `unsigned long`, so it's 8 bytes and never negative.

You will see it everywhere in functions that deal with memory: `malloc(size_t size)`, `memcpy(void *dest, const void *src, size_t n)`, `read(int fd, void *buf, size_t count)`, and `strlen` gives back a `size_t`. Just remember that it's unsigned. It becomes really important later!

## Recap: the assembly names

You already know these sizes from assembly. A byte is 8 bits, a word is 2 bytes, a dword is 4 bytes, and a qword is 8 bytes. This is just a recap, and here is how they line up with C on x86-64 Linux:

| Assembly | Bytes | C type |
|---|---|---|
| byte | 1 | `char` |
| word | 2 | `short` |
| dword | 4 | `int` |
| qword | 8 | `long`, `long long`, pointers, `size_t` |

## Weigh it!

Run `/challenge/run`. It will show you some C variables, one at a time, and ask how many bytes each one weighs on x86-64 Linux. Weigh them all, and the flag is yours!
